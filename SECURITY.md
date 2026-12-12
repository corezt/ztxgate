# Security

CoreZT takes a defense-in-depth approach to securing ZTXGate. Security controls are incorporated into its network architecture, authentication mechanisms, and deployment model, with consideration for evolving cryptographic threats, including future quantum computing capabilities.

## Current Security Measures

### Enrollment Portal — HAProxy Front End

The public enrollment path is now fronted by HAProxy, introducing a dedicated proxy boundary between external clients and the enrollment service.

This reduces the direct exposure of the gateway's enrollment service and establishes a more clearly separated security boundary.

The separation also improves cryptographic agility by allowing future TLS security enhancements, including hybrid post-quantum key exchange, to be evaluated and introduced at the public edge independently of the gateway implementation.

### WireGuard — Pre-Shared Key Protection

ZTXGate uses WireGuard to establish encrypted tunnels between endpoints and the gateway.

WireGuard peers are configured with an additional pre-shared key (PSK), mixed into the handshake's cryptographic key derivation alongside the standard public-key cryptography.

This provides an additional layer of symmetric cryptographic protection and improves resilience against potential future quantum attacks on classical key-exchange mechanisms.

The PSK approach is an important interim measure in ZTXGate's post-quantum readiness strategy, while preserving compatibility with the existing WireGuard architecture.

## Post-Quantum Readiness

These architectural improvements strengthen ZTXGate's preparedness for the transition toward post-quantum cryptography:

- **Improved cryptographic agility:** HAProxy provides a separate public-facing security boundary where future TLS cryptographic enhancements can be introduced with reduced impact on the gateway.
- **Additional symmetric protection:** WireGuard PSK adds a symmetric cryptographic layer that provides an additional hedge against future quantum attacks on classical key exchange.
- **Incremental migration:** The architecture allows cryptographic improvements to be introduced progressively without requiring an immediate redesign of the core networking architecture.

These measures improve post-quantum readiness but do not constitute a claim of full post-quantum cryptographic security. Adoption of standardized post-quantum algorithms and hybrid key-exchange mechanisms remains part of the ongoing security roadmap.

## Security Reporting

We welcome responsible disclosure of security vulnerabilities.

Please report suspected security issues privately to the project maintainers. Avoid creating public issues containing vulnerability details or proof-of-concept exploits. We encourage coordinated disclosure so reported issues can be investigated and addressed responsibly.

## Security Assurance

These measures represent ongoing improvements to ZTXGate's security architecture. They do not constitute a guarantee of security or a claim of independent security certification. Security remains an ongoing engineering and verification process.
