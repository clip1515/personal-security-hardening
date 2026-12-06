# Personal Security Hardening

Practical defensive security notes for macOS, iOS, and iPadOS.

Maintained by AK.Ita. This is a living documentation project, not a security product or certification.

## macOS baseline

- Enable FileVault and the macOS firewall.
- Enable stealth mode and review unnecessary inbound permissions.
- Keep automatic OS and security updates enabled.
- Review login items, background services, sharing settings, and browser extensions.
- Use Gatekeeper and install software only from trusted sources.

## VPN configuration

- Enable automatic VPN connection and avoid unnecessary trusted-network exceptions.
- Select a nearby VPN endpoint when latency matters.
- Enable the available Kill Switch. An application-level Kill Switch terminates selected applications and does not guarantee system-wide traffic blocking.
- Avoid conflicting VPN configurations.

## Safari hardening

- Prevent cross-site tracking and hide IP addresses from known trackers.
- Enable advanced tracking and fingerprinting protection for all browsing.
- Display full website addresses and enable fraudulent website warnings.
- Enable warnings before insecure HTTP connections.
- Review camera, microphone, location, download, and notification permissions.
- Minimize browser extensions. Keep JavaScript and cookies available where required for normal functionality.

## iOS and iPadOS

- Keep the operating system updated and review application permissions.
- Use automatic VPN connection where appropriate.
- A nearby VPN endpoint is generally preferable for video streaming and gaming. VPN use may affect latency or service availability.
- A VPN masks the public IP address from destination services but does not prevent location disclosure through GPS, account activity, or other identifiers.

## Validation status

| Check | Status |
| --- | --- |
| macOS FileVault | Enabled in settings |
| macOS firewall | Enabled in settings |
| VPN public IP | VPN-consistent endpoint observed in browser testing |
| DNS leak test | No obvious ISP DNS exposure in observed results |
| WebRTC leak test | No obvious non-VPN public IP exposure in observed results |
| IPv6 | Not reachable in observed test; not a comprehensive leak assessment |
| Application Kill Switch | Configured for Safari and Chrome |
| System-wide fail-closed behavior | Not verified |
| Reconnection and network-transition behavior | Requires further validation |
| iOS/iPadOS full-device validation | Not established by these macOS tests |

## Operational boundaries

These checks are point-in-time observations, not proof of anonymity or protection against all attacks. VPNs do not replace patching, endpoint protection, strong authentication, or safe software execution practices. On managed corporate devices, obtain IT approval before installing or changing VPN software.

## References

- [Apple Platform Security](https://support.apple.com/guide/security/welcome/web)
- [Apple macOS User Guide](https://support.apple.com/guide/mac-help/welcome/mac)
- [NordVPN Support](https://support.nordvpn.com/)
- [IP leak testing](https://ipleak.net/)

No personal IP addresses, network names, credentials, or device identifiers are included in this repository.
