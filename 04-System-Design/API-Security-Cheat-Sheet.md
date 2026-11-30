# API Security Cheat Sheet — Banking Microservices

> Principal Engineer interview reference covering encryption, HTTPS/TLS, OpenShift Route termination, Istio mTLS, OAuth 2.0, JWT/JWKS, key rotation, and defence-in-depth API design.

## 1. Security objectives and terminology

A secure API design should address:

- **Confidentiality:** unauthorised parties cannot read data.
- **Integrity:** data cannot be modified undetected.
- **Authentication:** establish who the caller or workload is.
- **Authorisation:** determine what the authenticated identity is allowed to do.
- **Availability:** protect the API from abuse and resource exhaustion.

Keep these concepts separate in interviews. Encryption does not automatically provide authorisation, and authentication does not automatically grant permission to every operation.

## 2. Encryption foundations

### 2.1 Symmetric encryption

The same secret key is used to encrypt and decrypt data.

- Example: AES-128, AES-192, AES-256.
- AES has a 128-bit block size.
- AES-GCM is an authenticated-encryption mode: it provides confidentiality and integrity/authenticity of the encrypted data when used correctly.
- Both parties must obtain the secret key securely.

**Where used:** bulk data encryption and the traffic encryption inside a TLS connection.

### 2.2 Asymmetric cryptography

Uses a mathematically related public/private key pair.

- The public key can be distributed.
- The private key must remain protected.
- Public-key encryption can protect information for the private-key owner (for example, RSA-OAEP).
- Digital signatures are created with a private signing key and verified with the corresponding public key (for example, RSA-PSS or ECDSA).

A digital signature is not simply “encryption with the private key.” Conceptually, the signer signs a digest using a signature algorithm; the verifier checks the signature using the public key.

### 2.3 Hybrid encryption

Public-key operations are generally not used to encrypt large application payloads directly.

A typical hybrid design:
1. Generate a random symmetric data-encryption key.
2. Encrypt the payload using an authenticated symmetric algorithm such as AES-GCM.
3. Protect or establish the symmetric key using an appropriate public-key mechanism.
4. Send the encrypted payload and the required key/nonce/metadata.
5. The recipient recovers the symmetric key and decrypts/authenticates the payload.

**TLS uses a related but important variation:** TLS 1.3 commonly uses ephemeral Diffie–Hellman key agreement (ECDHE) so both endpoints derive shared traffic secrets. It does not normally send an AES traffic key encrypted in the handshake. Symmetric traffic keys then protect records on that TLS connection.

## 3. HTTPS and TLS

HTTPS is HTTP carried over TLS. TLS protects data in transit and authenticates the server to the client using certificates.

### 3.1 Simplified TLS 1.3 handshake

1. Client sends a `ClientHello` with supported TLS versions, cipher suites and key-share information.
2. Server selects parameters and responds with its key share and certificate (among other handshake messages).
3. Client validates the certificate chain, validity and hostname/service identity.
4. The endpoints derive shared secrets using ephemeral key agreement and derive symmetric traffic keys.
5. The handshake is authenticated; application data is then exchanged in encrypted TLS records.

Common TLS 1.3 authenticated-encryption algorithms include AES-GCM and ChaCha20-Poly1305.

**Certificate:** binds an identity (such as a DNS name or workload identity) to a public key and is signed by a trusted Certificate Authority (CA). The certificate is public; its associated private key must be protected.

### 3.2 TLS termination locations

TLS termination is the point where a TLS connection is decrypted. It can occur at an API Gateway, OpenShift Router/Ingress, service-mesh proxy, or the application server.

Common patterns:

- **Edge termination:** client TLS ends at the router; router forwards HTTP to the backend.
- **Re-encrypt termination:** client TLS ends at the router; router creates a separate TLS connection to the backend.
- **Passthrough termination:** router forwards the encrypted TLS connection to the backend; backend terminates TLS.

TLS termination choice is an architecture decision based on trust boundaries, need for HTTP inspection/routing, certificate ownership, data sensitivity and operational complexity.

### 3.3 OpenShift Route termination

| Route type | Where incoming TLS ends | Router-to-backend traffic | Can router inspect HTTP paths? | Backend TLS certificate |
|---|---|---|---|---|
| Edge | OpenShift Router | HTTP | Yes | Not required for this hop |
| Passthrough | Backend application | Original TLS connection is passed through | No; router uses TLS SNI for route selection | Required |
| Re-encrypt | OpenShift Router | A new HTTPS/TLS connection | Yes | Required |

**Edge**
- Router presents the external certificate and decrypts client traffic.
- Backend receives HTTP on the router-to-backend hop.
- Use only when that internal hop is acceptable as plaintext within the defined trust boundary.

**Passthrough**
- Router does not decrypt the TLS stream.
- Backend presents the certificate and terminates TLS.
- Router cannot inspect HTTP headers or URL paths because HTTP remains encrypted.

**Re-encrypt**
- There are two independent TLS sessions: client-to-router and router-to-backend.
- Router decrypts the first session, can inspect HTTP, then encrypts traffic for the backend.
- Configure the router with the appropriate destination CA trust so it can validate the backend certificate. The backend must present a certificate trusted by that configuration.

Illustrative OpenShift Route fragment (certificate and CA values are environment-specific):

```yaml
apiVersion: route.openshift.io/v1
kind: Route
metadata:
  name: payment-service
spec:
  to:
    kind: Service
    name: payment-service
  tls:
    termination: reencrypt
    destinationCACertificate: |
      -----BEGIN CERTIFICATE-----
      <backend-ca-certificate>
      -----END CERTIFICATE-----
```

The external certificate/key may be configured on the Route or managed by the platform, depending on the cluster setup. Do not commit real private keys, passwords or production certificates to source control.

### 3.4 HTTPS in Spring Boot

If TLS terminates directly in the embedded server (for example, Tomcat), Spring Boot can be configured with a keystore:

```yaml
server:
  port: 8443
  ssl:
    enabled: true
    key-store: file:/run/secrets/payment-service.p12
    key-store-password: ${KEYSTORE_PASSWORD}
    key-store-type: PKCS12
    key-alias: payment-service
```

A PKCS12 keystore contains the server certificate and associated private key. Supply the password through a secret-management mechanism, not a committed configuration file.

In Kubernetes/OpenShift, TLS may instead terminate at the router/gateway or service mesh. Choose one deliberately and document each hop; do not assume that enabling HTTPS at the public endpoint automatically encrypts every internal network hop.

## 4. Mutual TLS (mTLS) and Istio

### 4.1 TLS vs mTLS

- **Normal server-authenticated TLS:** client validates the server certificate.
- **mTLS:** both sides present certificates and validate the peer. It provides mutual cryptographic identity and encrypts the connection.

mTLS is useful for service-to-service communication because it establishes workload identity at the transport layer.

### 4.2 Istio service-to-service flow

Example: Payment Service calls Account Service.

1. Payment application sends a request.
2. Istio's outbound Envoy proxy intercepts the traffic.
3. Envoy establishes an mTLS connection with the Account workload's inbound Envoy proxy.
4. The proxies authenticate each other using workload certificates.
5. The receiving proxy forwards the request to the Account application.

Istio's control plane and certificate infrastructure provision and rotate workload certificates according to mesh configuration. Exact interception and gateway topology depends on deployment mode and mesh configuration.

**Responsibilities:**
- OpenShift Route/Ingress: external north-south entry into the cluster.
- Istio/Envoy: service-mesh traffic management and, when configured, east-west mTLS and workload identity.
- OAuth2/JWT: application-level identity and permissions.

mTLS does not by itself mean that a workload is authorised to call every API. Use Istio authorisation policies and/or application-level authorisation as required by the threat model.

## 5. OAuth 2.0 for service-to-service calls

OAuth 2.0 is an authorisation framework. For a machine-to-machine call with no end-user context, the common flow is **Client Credentials**.

Example: Payment Service calls Account Service; TIAA is the Authorization Server.

1. Payment Service authenticates to TIAA's token endpoint using its registered client authentication method.
2. It requests an access token for the required scope.
3. TIAA authenticates the client and issues an access token with permitted claims/scopes.
4. Payment Service calls Account Service with the token in the `Authorization: Bearer` header.
5. Account Service validates the token and enforces the required permission.

Illustrative token request:

```http
POST /oauth2/token HTTP/1.1
Host: tiaa.example.com
Content-Type: application/x-www-form-urlencoded
Authorization: Basic <client-authentication>

grant_type=client_credentials&scope=account.read
```

The exact client authentication method is provider-specific. Use HTTPS. Protect client secrets with Vault or an equivalent secret manager; do not hardcode them or commit them to Git. Where supported and appropriate, stronger client authentication such as private-key JWT or mutual TLS can be considered.

Illustrative API call:

```http
GET /accounts/12345/balance HTTP/1.1
Host: account-service
Authorization: Bearer <access-token>
```

The caller should normally cache a token and reuse it until shortly before expiry, rather than requesting a new token for every API call. Handle expiry and refresh/re-acquisition according to the provider's policy.

## 6. JWT, JWS and JWE

### 6.1 JWT structure

A compact signed JWT commonly has three Base64URL-encoded parts:

`HEADER.PAYLOAD.SIGNATURE`

Example claims (illustrative only):

```json
{
  "iss": "https://tiaa.example.com",
  "sub": "payment-service",
  "aud": "account-service",
  "scope": "account.read",
  "exp": 1790000000
}
```

Common claims:
- `iss`: issuer.
- `sub`: subject/client identity.
- `aud`: intended audience/resource server.
- `exp`: expiry time.
- `iat`: issued-at time.
- `scope` or equivalent claims: granted permissions, subject to the issuer's token profile.

A normal signed JWT payload is encoded, not encrypted. Anyone holding the token can generally decode and read its claims. Do not put secrets or sensitive personal data in a signed-only JWT.

### 6.2 JWS vs JWE

- **JWS (JSON Web Signature):** provides integrity and issuer authenticity through a signature; payload remains readable.
- **JWE (JSON Web Encryption):** encrypts the content to provide confidentiality as well.

Use JWE only when payload confidentiality is required beyond transport protection, for example when data must remain confidential across trusted intermediaries. HTTPS/TLS already protects data in transit between TLS endpoints.

A signed JWT is not automatically encrypted. A sign-then-encrypt design can place a JWS inside a JWE when both integrity/authenticity and confidentiality are required.

## 7. JWT validation and JWKS

### 7.1 Who signs and who verifies?

- TIAA Authorization Server signs the JWT using its private signing key.
- Account Service verifies the signature using TIAA's corresponding public key.
- Account Service obtains public keys from TIAA's JWKS endpoint (JSON Web Key Set), typically through discovery/configuration.

Illustrative endpoint:

`https://tiaa.example.com/.well-known/jwks.json`

The actual JWKS URI should be obtained from the authorization server's trusted metadata/configuration, not guessed.

### 7.2 Validation checklist

A resource server must not merely Base64-decode the token. It should validate:

1. Signature using a trusted key and an explicitly allowed algorithm.
2. Issuer (`iss`) matches the trusted authorization server.
3. Audience (`aud`) includes the receiving API/resource server.
4. Expiry (`exp`) and relevant time claims are valid.
5. Required scope/roles/permissions are present.
6. Token type and other profile-specific constraints, where applicable.

Reject tokens with invalid signatures, unsupported algorithms, wrong issuer/audience, expired validity or insufficient permissions.

For JWT access tokens, a resource server can normally validate locally using cached public keys; it does not need to call TIAA for every request. Opaque tokens may require introspection depending on the architecture.

### 7.3 JWKS and key rotation

The JWT header includes a Key ID (`kid`) that identifies the signing key used.

When TIAA rotates signing keys:
1. TIAA begins signing new tokens with the new private key and publishes the corresponding public key in JWKS.
2. Account Service reads the token's `kid`.
3. It selects the matching public key from its cached JWKS.
4. If the key is not cached, it refreshes JWKS and retries key selection safely.
5. It verifies the signature.

Plan an overlap period in which old and new public keys are both published, so still-valid tokens signed with the old key remain verifiable. Retire the old public key only after tokens signed with it can no longer be valid, subject to the issuer's rotation and incident-response policy.

Never ask a calling service to send its private key to validate a JWT. The verifier needs the issuer's public key.

## 8. Combining mTLS and OAuth2/JWT

These mechanisms complement each other.

| Mechanism | Main question answered | Security contribution |
|---|---|---|
| TLS | Is the connection encrypted and is the server identity validated? | Transport confidentiality, integrity and server authentication |
| mTLS | Which workload is on the other end of this connection? | Mutual workload authentication plus encrypted transport |
| OAuth2 access token | What access has the authorization server granted to this client? | Delegated or machine-client authorisation |
| JWT validation | Is this token trusted, intended for this API and still valid? | Token authenticity and claims validation |
| API/Istio authorisation policy | Is this identity allowed to invoke this operation? | Enforcement of access policy |

Example: Payment Service calls Account Service:
- Istio mTLS authenticates the Payment and Account workloads and encrypts the connection.
- Payment Service obtains an access token from TIAA using Client Credentials.
- Account Service validates the token's signature, issuer, audience, expiry and scope.
- Account Service permits the balance operation only if the required policy is satisfied.

Whether every internal call requires both mTLS and an OAuth2 token is a deliberate security architecture decision. Consider threat model, network boundaries, identity propagation, policy ownership and operational cost.

## 9. API security strategy — interview answer

**Question: How would you design API security for a banking microservices architecture?**

> "I would use a defence-in-depth approach and define security controls at the transport, workload, application and platform layers.
>
> For external API traffic, I would enforce HTTPS using TLS 1.2 or TLS 1.3. At the OpenShift edge, I would choose the TLS termination mode based on the trust boundary and routing requirements. For example, re-encrypt termination allows the router to inspect HTTP requests while maintaining TLS on the router-to-backend hop.
>
> For internal service-to-service communication, I would evaluate Istio mTLS to establish workload identity and encrypt east-west traffic. At the application layer, I would use OAuth2 Client Credentials for machine-to-machine calls. The receiving service would validate the access token's signature, issuer, audience, expiry and required scopes before authorising the operation.
>
> I would also apply least-privilege gateway and service policies, rate limiting, request validation, idempotency for payment operations, secure secret and key management, certificate and signing-key rotation, audit logging, and encryption at rest.
>
> Finally, I would validate the design against the API's exposure, data classification, threat model, availability and latency requirements, and operational complexity. The goal is to ensure that only authenticated and authorised callers can perform permitted operations while sensitive data is protected across every trust boundary."

## 10. Spring Boot resource-server configuration

For a Spring Boot API that validates JWT access tokens, Spring Security Resource Server can be configured with a trusted issuer:

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://tiaa.example.com
```

This is a starting point, not a complete security policy. The application must also enforce endpoint permissions/scopes and ensure the expected audience is validated. Exact configuration depends on the issuer's metadata, token profile and Spring Security version.

## 11. Common interview mistakes

- Saying HTTPS encrypts data all the way to the backend without checking where TLS terminates.
- Confusing Edge and Re-encrypt: Edge sends HTTP to the backend; Re-encrypt establishes a second TLS connection.
- Saying a Passthrough router can inspect HTTP paths. It cannot inspect encrypted HTTP content.
- Assuming mTLS replaces OAuth2/JWT authorisation.
- Assuming a JWT is encrypted. A signed JWS payload is readable.
- Saying the resource server decrypts a JWT with the public key. It verifies the signature.
- Treating Base64URL decoding as JWT validation.
- Forgetting audience validation; a valid token for a different API should not be accepted.
- Fetching JWKS on every API request instead of using a managed cache.
- Rotating a signing key without an overlap plan for still-valid tokens.
- Committing private keys, client secrets, keystore passwords or production certificates to source control.

## 12. Quick revision questions

1. What is the difference between symmetric and asymmetric encryption?
2. What does TLS protect, and what happens during a TLS handshake?
3. When would you choose Edge, Passthrough or Re-encrypt on an OpenShift Route?
4. Why does Re-encrypt require backend TLS and destination CA trust?
5. What is the difference between OpenShift Router and Istio Envoy responsibilities?
6. What does mTLS establish, and what does it not authorise?
7. Why is Client Credentials appropriate for service-to-service calls without a user?
8. Who signs a JWT, and how does a resource server verify it?
9. What is the difference between JWS and JWE?
10. Why must a resource server validate issuer, audience, expiry and scopes?
11. How does `kid` help with JWKS key rotation?
12. Why should mTLS and OAuth2/JWT be treated as complementary controls?

---

## Key mental model

- **TLS:** protect the network connection.
- **mTLS:** authenticate both workloads on that connection.
- **OAuth2:** obtain an access token representing granted access.
- **JWT validation:** verify the token and its claims.
- **Authorisation policy:** decide whether the requested operation is permitted.
- **Gateway/mesh controls:** enforce additional traffic and workload policies.
