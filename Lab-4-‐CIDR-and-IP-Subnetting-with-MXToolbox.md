# CIDR and IP Subnetting with MXToolbox

**CIDR (Classless Inter-Domain Routing)** is a way to represent an IP network using an IP address followed by a slash (`/`) and a number. This number tells us how many bits of the IPv4 address are used to identify the network.

An IPv4 address contains **32 bits**. Consider `10.0.0.0/24`:

```text
10.0.0.0/24
         └── 24 bits identify the network

32 total bits − 24 network bits = 8 remaining bits
2^8 = 256 total IP addresses in this /24 block
```

The **CIDR prefix determines the size of the network**. A smaller prefix such as `/16` covers more addresses, while a larger prefix such as `/24` covers fewer addresses.

| CIDR example | Subnet mask | Total IP addresses | Typical usable host addresses* |
|---|---|---:|---:|
| `10.0.0.0/16` | `255.255.0.0` | 65,536 | 65,534 |
| `10.0.0.0/24` | `255.255.255.0` | 256 | 254 |
| `10.0.0.0/25` | `255.255.255.128` | 128 | 126 |
| `10.0.0.0/26` | `255.255.255.192` | 64 | 62 |

*The usable-host count shown here is for conventional IPv4 subnets. It excludes the network and broadcast addresses. Cloud providers may reserve additional addresses.*

**IP subnetting** is the process of dividing a large IP network into smaller networks called **subnets**. Each subnet receives its own range of IP addresses. This makes it easier to organize devices, separate networks, and allocate addresses efficiently.

**Simple example:** A network `192.168.1.0/24` contains 256 addresses. We can divide it into two `/25` subnets:

```text
Original network: 192.168.1.0/24  → 256 total IP addresses

Subnet 1: 192.168.1.0/25    → 192.168.1.0   – 192.168.1.127  (128 IPs)
Subnet 2: 192.168.1.128/25  → 192.168.1.128 – 192.168.1.255  (128 IPs)
```

Notice that subnetting **does not increase the total number of IP addresses**. It divides the same address range into smaller, separate blocks.

The two formulas used are:

```text
Total IP addresses per subnet = 2^(32 − CIDR prefix)
Number of subnets created     = 2^(new prefix − original prefix)
```

**About MXToolbox**

[MXToolbox](https://mxtoolbox.com/SubnetCalculator.aspx) is an online platform offering tools for checking and troubleshooting network, DNS, email, and IP-related information. Its **Subnet Calculator** displays IP address ranges, CIDR prefixes, subnet masks, total address counts, and their decimal and hexadecimal representations.

Open the [MXToolbox Subnet Calculator](https://mxtoolbox.com/SubnetCalculator.aspx).

<img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/mxtoolbox-live-01-calculator.png" alt="Live screenshot showing the MXToolbox Subnet Calculator input field, prefix dropdown and Calculate button" width="900">

*Figure 1 — MXToolbox Subnet Calculator (original website screenshot).*

**Using the calculator**

1. Enter the IP address, for example, `10.0.0.0`.
2. Select `/16` from the **mask** dropdown. Alternatively, enter the full CIDR value `10.0.0.0/16` in the input field.
3. Click **Calculate**.
4. Read the resulting network details. Repeat the same process with `/24` to compare the address ranges.

**What the calculator parameters mean**

| Parameter shown in MXToolbox | Explanation |
|---|---|
| **Input** | The IP address and CIDR prefix supplied to the calculator, e.g. `10.0.0.0/16`. |
| **Input IP** | Only the input IPv4 address, e.g. `10.0.0.0`. |
| **Input Long** | The input IP expressed as one decimal number (32-bit integer), e.g. `167772160`. |
| **Input Hex** | The same input IP expressed in hexadecimal, e.g. `0A.00.00.00`. |
| **CIDR** | The network address with its prefix, e.g. `10.0.0.0/16`. |
| **CIDR IP Range** | The first and last IPv4 addresses belonging to the subnet. |
| **CIDR Long Range** | The first and last IP addresses expressed as decimal integers. |
| **CIDR Hex Range** | The first and last IP addresses expressed in hexadecimal. |
| **IPs in Range** | Total number of addresses in the block, including network and broadcast addresses. |
| **Mask Bits** | Number of network bits, e.g. `16` for `/16` or `24` for `/24`. |
| **Subnet Mask** | Decimal representation of the network mask, e.g. `255.255.255.0` for `/24`. |
| **Hex Subnet Mask** | The same subnet mask in hexadecimal, e.g. `FF.FF.FF.00` for `/24`. |

For basic subnetting calculations, pay particular attention to **CIDR IP Range**, **IPs in Range**, **Mask Bits**, and **Subnet Mask**. The **Long** and **Hex** values show the same addresses in different number formats; they are not additional IP addresses.

**Practical example — Divide `10.0.0.0/16` into `/24` subnets**

We start with the original private IP network `10.0.0.0/16`. Its IP range is `10.0.0.0 – 10.0.255.255`.

**Step 1 — Calculate the original `/16` network**

Enter `10.0.0.0` and choose `/16`, then select **Calculate**.

<img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/mxtoolbox-live-02-parent-16.png" alt="Live MXToolbox screenshot for 10.0.0.0/16 showing 65536 IP addresses and subnet mask 255.255.0.0" width="900">

*Figure 2 — Actual MXToolbox result for `10.0.0.0/16`.*

The screenshot shows:

- **CIDR:** `10.0.0.0/16` — the original network block.
- **CIDR IP Range:** `10.0.0.0 – 10.0.255.255` — the complete range of IPs covered.
- **IPs in Range:** `65,536` — the number of addresses inside the `/16` network.
- **Mask Bits:** `16` — the first 16 bits identify the network.
- **Subnet Mask:** `255.255.0.0` (hexadecimal: `FF.FF.00.00`).
- **Input Long:** `167772160`; **CIDR Long Range:** `167772160 – 167837695`.
- **Input Hex:** `0A.00.00.00`; **CIDR Hex Range:** `0A.00.00.00 – 0A.00.FF.FF`.

**Step 2 — Calculate how many `/24` subnets fit into `/16`**

```text
Original network   = 10.0.0.0/16
Target subnet size = /24
Additional network bits = 24 − 16 = 8

Number of /24 subnets = 2^8 = 256
Addresses in each /24 = 2^(32 − 24) = 256
Check: 256 subnets × 256 addresses = 65,536 addresses
```

The network becomes **256 separate `/24` subnets**, each containing **256 total addresses**.

<img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/cidr-16-to-24-overview.png" alt="Diagram showing a 10.0.0.0/16 parent network divided into 256 separate /24 subnets" width="850">

*Figure 3 — Structure of `10.0.0.0/16` divided into 256 `/24` subnet blocks (explanatory diagram).*


**Step 3 — Calculate the first `/24` subnet (`10.0.0.0/24`)**

Enter `10.0.0.0`, select `/24`, and click **Calculate**.

<img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/mxtoolbox-live-03-first-24.png" alt="Live MXToolbox screenshot of first /24 network 10.0.0.0/24 showing range 10.0.0.0 to 10.0.0.255" width="900">

*Figure 4 — Actual MXToolbox result for the first `/24` subnet.*

- **CIDR:** `10.0.0.0/24`.
- **CIDR IP Range:** `10.0.0.0 – 10.0.0.255`.
- **IPs in Range:** `256`; **Mask Bits:** `24`.
- **Subnet Mask:** `255.255.255.0` (hexadecimal: `FF.FF.FF.00`).
- **Input Long:** `167772160`; **CIDR Long Range:** `167772160 – 167772415`.
- **Input Hex:** `0A.00.00.00`; **CIDR Hex Range:** `0A.00.00.00 – 0A.00.00.FF`.

In a conventional IPv4 network, `10.0.0.0` is the **network address** and `10.0.0.255` is the **broadcast address**. The 254 usual host addresses are `10.0.0.1 – 10.0.0.254`.

**Step 4 — Calculate the next `/24` subnet (`10.0.1.0/24`)**

Enter `10.0.1.0`, select `/24`, and click **Calculate**.

<img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/mxtoolbox-live-04-second-24.png" alt="Live MXToolbox screenshot for next /24 subnet 10.0.1.0/24 showing range 10.0.1.0 to 10.0.1.255" width="900">

*Figure 5 — Actual MXToolbox result for the second `/24` subnet.*

- **CIDR:** `10.0.1.0/24`.
- **CIDR IP Range:** `10.0.1.0 – 10.0.1.255`.
- **IPs in Range:** `256`; **Mask Bits:** `24`.
- **Subnet Mask:** `255.255.255.0` (hexadecimal: `FF.FF.FF.00`).
- **Input Long:** `167772416`; **CIDR Long Range:** `167772416 – 167772671`.
- **Input Hex:** `0A.00.01.00`; **CIDR Hex Range:** `0A.00.01.00 – 0A.00.01.FF`.

The second subnet starts at **`10.0.1.0`**, not `10.0.0.256`—the maximum value in each IP address octet is **255**. After the fourth octet reaches 255, the third octet advances by 1.

**Complete `/24` subnet pattern**

```text
Subnet 1     10.0.0.0/24    → 10.0.0.0   – 10.0.0.255
Subnet 2     10.0.1.0/24    → 10.0.1.0   – 10.0.1.255
Subnet 3     10.0.2.0/24    → 10.0.2.0   – 10.0.2.255
    ...
Subnet 254   10.0.253.0/24  → 10.0.253.0 – 10.0.253.255
Subnet 255   10.0.254.0/24  → 10.0.254.0 – 10.0.254.255
Subnet 256   10.0.255.0/24  → 10.0.255.0 – 10.0.255.255
```

**Key learning:** The `/16` block contains **65,536 total addresses**. Subnetting it into `/24` produces **256 smaller blocks of 256 addresses each**. The address space stays the same; only its division into networks changes.


