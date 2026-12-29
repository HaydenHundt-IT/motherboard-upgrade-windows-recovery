# Motherboard Upgrade & Windows Recovery

**Hands-on IT support case study | December 2026**

A desktop motherboard replacement that evolved into a Windows authentication and network connectivity incident. I migrated the existing hardware to a new motherboard, recovered access to Windows 11 without reinstalling the operating system, and restored wireless connectivity using a temporary Arch Linux network-sharing configuration.

## Project overview

**Objective:** Upgrade the motherboard in an existing gaming and virtualization workstation while retaining its processor, memory, storage, graphics card, operating system, and existing workstation environment.

**Outcome:** The system successfully reached the Windows 11 sign-in screen. After resolving a Windows Hello PIN issue and missing wireless connectivity, I regained access to the desktop, installed the essential motherboard drivers, and confirmed the PC could connect to Wi-Fi without the temporary Ethernet connection.

**Skills demonstrated:** PC hardware servicing, component compatibility, BIOS/UEFI awareness, ESD precautions, Windows troubleshooting, device drivers, Linux networking, DHCP, DNS forwarding, NAT, identity verification, and systematic fault isolation.

## Hardware and software

| Component | Configuration |
|---|---|
| Original motherboard | MSI PRO H610M-G WIFI |
| Replacement motherboard | MSI B760 GAMING PLUS WIFI (ATX, Intel LGA1700, DDR5) |
| Processor | Intel Core i5-14400F |
| Memory | Two Corsair Vengeance DDR5 modules |
| Primary storage | Samsung 990 PRO 2 TB NVMe SSD |
| Graphics | MSI NVIDIA GeForce RTX discrete GPU |
| Operating system | Existing Windows 11 installation |
| Troubleshooting device | Lenovo Yoga laptop running Arch Linux |
| Network tools | NetworkManager (`nmcli`), Ethernet cable, USB-C-to-Ethernet adapter |

The Intel processor does not include integrated graphics, so the display was connected to the discrete graphics card rather than the motherboard video outputs. Exact RAM capacity, configured memory speed, and RTX model are intentionally not stated here because they have not yet been verified for this report.

## 1. Compatibility and preparation

- Identified the CPU socket requirements: the existing Intel processor requires LGA1700. An initially considered AMD B850/AM5 board was incompatible and was not used.
- Selected an Intel B760 DDR5 motherboard to retain the existing CPU and memory.
- Confirmed that the case could accommodate a full-size ATX motherboard.
- Disconnected AC power and switched off the power supply before handling components.
- Removed the graphics card, SSD, RAM, CPU cooler, power connectors, front-panel connections, and original motherboard.
- Retained the existing CPU cooler mounting hardware and set aside the original motherboard's detachable Wi-Fi hardware.

## 2. Motherboard installation

I installed the reusable components on the new motherboard before completing the case installation.

1. Visually inspected the LGA1700 socket, handled the CPU by its edges, aligned the CPU orientation markings, and secured the retention mechanism.
2. Installed the Samsung NVMe SSD in the primary M.2 slot and reinstalled the motherboard's thermal-pad-equipped M.2 heatsink after removing its protective film.
3. Installed the two DDR5 modules in slots A2 and B2.
4. Cleaned the old thermal compound from the CPU and cooler, applied fresh compound, and mounted the cooler using its existing compatible backplate.
5. Installed the new rear I/O shield and mounted the motherboard in the case, checking mounting-hole and standoff alignment.
6. Reattached the CPU cooler fan, graphics card and support bracket, case fan connections, front-panel connections, front USB connectors, and audio header.
7. Connected the 24-pin ATX power connector, primary 8-pin CPU power connector, and 8-pin PCIe graphics card power connector.
8. Connected the new motherboard's external Wi-Fi antennas and checked for loose hardware or cables near fans.

## 3. First boot and incident identification

The first boot reached the Windows 11 sign-in screen. This confirmed that the machine was capable of completing startup and loading the existing operating system.

Two issues prevented access to the desktop:

| Observation | Interpretation |
|---|---|
| Windows reported that the existing PIN was unavailable. | A motherboard replacement changes the TPM-backed Windows Hello environment; the existing PIN needed to be established again. |
| The PIN setup process required internet access. | Microsoft account identity verification could not proceed without connectivity. |
| The network menu showed airplane mode but no available Wi-Fi networks. | The replacement motherboard's wireless adapter was likely not yet supported by the installed driver. |
| The Ethernet cable could not reach the router. | A temporary alternative network path was needed. |
| USB tethering with a phone was unsuccessful. | A different connectivity method was required. |
| Password sign-in was not offered on the sign-in screen. | The normal password fallback was unavailable. |

I avoided reinstalling Windows, resetting the computer, clearing the TPM, or modifying account security settings just to bypass the sign-in problem.

## 4. Recovery: temporary Linux internet sharing

I connected an Arch Linux laptop to the gaming PC using Ethernet and a USB-C-to-Ethernet adapter. The laptop remained connected to Wi-Fi.

### Network topology

```mermaid
flowchart LR
    Internet((Internet)) --> Router[Wi-Fi router]
    Router -->|Wi-Fi| Laptop[Arch Linux laptop]
    Laptop -->|Ethernet - DHCP and NAT| PC[Windows 11 desktop]
```

The laptop acted as a temporary IPv4 router, not a transparent Ethernet bridge. NetworkManager's shared mode provided a local IP address to the PC through DHCP, forwarded DNS requests, and used NAT to share the laptop's upstream connection.

### Implementation

First, I inspected available network interfaces:

```bash
nmcli device status
```

The laptop's wireless interface was connected, and the Ethernet interface was detected. On the desktop, Windows reported an unidentified Ethernet network without internet access.

The following commands document the recovery method. The Ethernet interface in this case was `enp0s13f0u1`; substitute the interface reported by `nmcli` on another machine.

```bash
# Check the DHCP/DNS helper dependency.
command -v dnsmasq

# If missing, install the package using the normal Arch package manager.
sudo pacman -S dnsmasq

# Create a separate, non-autoconnecting Ethernet sharing profile.
sudo nmcli con add type ethernet ifname enp0s13f0u1 \
  con-name PC-Internet ipv4.method shared connection.autoconnect no

# Activate the share.
sudo nmcli con up PC-Internet
```

This approach avoided changing the laptop's existing Wi-Fi profile. The gaming PC was then restarted with the laptop and Ethernet cable still connected.

**Verification:** Windows recovered internet access sufficiently to complete the PIN recovery process and reach the desktop.

## 5. Permanent driver remediation

After signing in, I downloaded drivers for the exact replacement motherboard model from MSI's official support page instead of using an unverified third-party driver updater.

| Driver | Purpose | Installation status |
|---|---|---|
| Intel Wi-Fi | Wireless connectivity | Installed; Wi-Fi connection verified |
| Intel chipset | Platform hardware identification and configuration | Installed |
| Intel Management Engine | Windows interface to Intel management firmware | Installed |
| Intel Bluetooth | Bluetooth device connectivity | Installed |
| Realtek PCIe Ethernet | Wired networking | Installed |
| Realtek HD Universal Audio | Onboard audio | Installed |

I extracted the driver packages and used their supplied setup applications. The Intel wireless package was installed first so the gaming PC could connect independently before any additional downloads.

The Intel graphics driver was unnecessary because the CPU does not have integrated graphics. Optional utilities, RAID drivers, and BIOS/firmware updates were not part of the initial recovery procedure.

### Remove the temporary network configuration

After confirming standalone Wi-Fi access, I disconnected the temporary Ethernet link. The cleanup procedure for the temporary NetworkManager profile was:

```bash
sudo nmcli con delete PC-Internet
```

This targets the temporary connection profile rather than the laptop's regular wireless connection.

## 6. Results and acceptance testing

The following results reflect the observed state at the end of driver installation, rather than assuming every component has been stress-tested.

| Check | Status |
|---|---|
| System powers on and reaches Windows | Passed |
| Existing Windows desktop accessible | Passed |
| Windows Hello PIN recovery | Resolved |
| Temporary Ethernet internet access | Passed |
| Native Wi-Fi connection without temporary Ethernet | Passed |
| Essential motherboard driver installation | Reported complete; final restart in progress |
| CPU temperature and fan RPM verification | Pending |
| Full RAM capacity and configured speed verification | Pending |
| Storage health and GPU identification | Pending |
| Device Manager and Windows activation verification | Pending |
| Bluetooth, wired networking, and audio functional tests | Pending |
| System stability and application/VM validation | Pending |

No benchmark results, temperature measurements, or performance gains are claimed before these checks have been completed.

## 7. Lessons learned

- **Compatibility comes first:** Motherboard socket, CPU support, memory type, and form factor must be checked together before purchasing hardware.
- **A successful boot is not the end of a repair:** Drivers, authentication, networking, cooling, and application functionality must also be validated.
- **Hardware changes can affect identity:** TPM-backed sign-in credentials may need to be recreated after replacing the motherboard.
- **Use the least disruptive recovery path:** Restore a supported sign-in flow and network connectivity rather than wiping a working OS.
- **Network fundamentals solve real incidents:** DHCP, DNS forwarding, NAT, and interface inspection made it possible to restore access without a long Ethernet cable.
- **Verify before closing a ticket:** Installation success and functional validation are different checkpoints.

## Evidence

Photographs documenting the work were taken throughout the upgrade. This version of the case study does not include photographs or screenshots; these can be added after redaction.

Recommended evidence for a future update to this repository:

- Original and replacement motherboards
- CPU, NVMe, RAM, and cooler installation
- Completed PC interior
- Windows PIN recovery error (redacted)
- Linux network interface status and sharing verification (redacted)
- Wi-Fi driver installation and successful connectivity
- Final hardware verification and stability test results

Before posting photos or screenshots publicly, redact account names, wireless network names, serial numbers, service tags, shipping labels, addresses, credential paths, and any private lab details. Do not include actual recovery keys or credentials.

## References

- [MSI B760 GAMING PLUS WIFI — product specifications](https://www.msi.com/Motherboard/B760-GAMING-PLUS-WIFI/Specification)
- [MSI B760 GAMING PLUS WIFI — official driver support](https://www.msi.com/Motherboard/B760-GAMING-PLUS-WIFI/support#driver)
- [Microsoft — Windows Hello PIN reset](https://support.microsoft.com/en-us/windows/security/change-or-reset-your-pin-in-windows)
- [NetworkManager — nmcli reference](https://www.networkmanager.dev/docs/api/latest/nmcli.html)
- [NetworkManager — shared IPv4 settings](https://www.networkmanager.dev/docs/api/latest/nm-settings-nmcli.html)
- [ArchWiki — NetworkManager](https://wiki.archlinux.org/title/NetworkManager)

---

*Personal hands-on IT support project. Performed by the portfolio author with AI-assisted troubleshooting guidance. This is an independently documented learning project, not a claim of professional employment or certification.*
