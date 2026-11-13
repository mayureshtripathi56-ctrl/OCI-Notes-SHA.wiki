# IPv4 Addressing and Manual Calculation of IP Addresses (/32, /31 and /30)

## Introduction

An **IP (Internet Protocol) address** identifies a device's network interface so that data can be sent to and from it on a network. IP addresses are used for communication within a local network and between networks, including the internet.

This tutorial explains IPv4 address structure, binary place values, subnet masking and the **manual method of calculating the number of IP addresses**. The calculation follows this order:

**Mark fixed bits with `0` and changeable bits with `1` → add binary `1` → find the place value of the result → obtain the total number of IP addresses.**

The examples use `10.0.0.0/32`, `10.0.0.0/31`, and `10.0.0.0/30`.

## IPv4 Address and Its Distribution

An IPv4 address is written in **four octets**, separated by dots. Each octet contains **8 bits**, so an IPv4 address has **32 bits** in total.

For example:

```text
          10        .        0        .        0        .        0
       Octet 1           Octet 2          Octet 3          Octet 4
        8 bits            8 bits           8 bits           8 bits

                     Total = 32 bits
```

![IPv4 octets and binary place values](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/ipv4-octets-and-binary-values.png)

A bit can be either **0 or 1**. The eight binary places in an octet have the following values:

```text
Binary position:    1    1    1    1    1    1    1    1
Place value:       2^7  2^6  2^5  2^4  2^3  2^2  2^1  2^0
Decimal value:     128   64   32   16    8    4    2    1
```

The place value changes from right to left:

- `2^0 = 1`
- `2^1 = 2`
- `2^2 = 4`
- `2^3 = 8`
- `2^4 = 16`
- `2^5 = 32`
- `2^6 = 64`
- `2^7 = 128`

With 8 bits, there are `2^8 = 256` possible combinations, corresponding to decimal values **0 to 255**. Here `2^8` gives the number of combinations; it is *not* a ninth bit or a place value in an 8-bit octet.

### How IP addresses are distributed

For example, when the first three octets are fixed as `10.0.0` and the last octet is allowed to change, the sequence is:

```text
10.0.0.0
10.0.0.1
10.0.0.2
     ...
10.0.0.254
10.0.0.255
```

This is the complete range of `10.0.0.0/24` (**256 total addresses**). The next `/24` block begins with `10.0.1.0` and ends with `10.0.1.255`.

## Subnet Masking: Fixed and Changeable Bits

**CIDR (Classless Inter-Domain Routing)** uses a suffix such as `/32`, `/31`, or `/30` to specify how many of the 32 IPv4 bits are fixed as the network prefix. The remaining bits are available to change within that address range.

For the manual method used in this tutorial:

- **`0` = fixed (masked) bit**
- **`1` = bit available for change**

Only the **last octet** is drawn because, in all three examples, the first 24 bits are fixed.

```text
CIDR              Last-octet marking         Meaning
--------------------------------------------------------------
10.0.0.0/32       0 0 0 0 0 0 0 0            No changeable bit
10.0.0.0/31       0 0 0 0 0 0 0 1            Last bit can change
10.0.0.0/30       0 0 0 0 0 0 1 1            Last two bits can change
```

**Important:** This is a **fixed/changeable-bit marking**, not the standard subnet mask written in binary, and not the actual last octet of the starting IP address. In networking terms, it is the last octet of the **wildcard mask (inverse subnet mask)**. A `1` marks a variable position; it does **not** mean that the bit must always be `1` in an IP address.

| CIDR | Standard subnet mask | Last-octet wildcard marking |
|---|---|---|
| `/32` | `255.255.255.255` | `00000000` |
| `/31` | `255.255.255.254` | `00000001` |
| `/30` | `255.255.255.252` | `00000011` |

## Manual Calculation of the Number of IP Addresses

The same four steps are used for each example:

1. Write the CIDR and its **last-octet marking**, using `0` for fixed bits and `1` for changeable bits.
2. **Add `1` to the binary marking.**
3. Read the resulting binary number by its **power-of-2 place value**.
4. The value obtained is the **total number of IP addresses** in that CIDR block.

This method works because a marking with all changeable bits set to `1` has the decimal value of the **largest possible offset** from the starting address. Adding `1` counts the starting address, whose offset is `0`.

### Example 1: `10.0.0.0/32`

For `/32`, all **32 bits are fixed**. Therefore, no bit is available to change.

**Step 1 — Mark the last octet:**

```text
0 0 0 0 0 0 0 0
```

**Step 2 — Add 1 in binary:**

```text
  0 0 0 0 0 0 0 0
+ 0 0 0 0 0 0 0 1
-----------------
  0 0 0 0 0 0 0 1
```

**Step 3 — Calculate the place value:**

```text
00000001 = 2^0 = 1
```

**Result: `10.0.0.0/32` contains 1 IP address: `10.0.0.0`.**

![Manual binary marking and addition for /32](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/manual-cidr-32.png)

### Example 2: `10.0.0.0/31`

For `/31`, **31 bits are fixed** and the **32nd (last) bit is available to change**.

**Step 1 — Mark the last octet:**

```text
0 0 0 0 0 0 0 1
              ^
         Changeable bit
```

The seven `0` bits represent fixed positions in this octet. The final `1` represents the one changeable position.

**Step 2 — Add 1 in binary:**

```text
  0 0 0 0 0 0 0 1
+ 0 0 0 0 0 0 0 1
-----------------
  0 0 0 0 0 0 1 0
```

In binary, `1 + 1 = 10`. Therefore, the rightmost bit becomes `0` and `1` is carried to the next position.

**Step 3 — Calculate the place value:**

```text
00000010 = 2^1 = 2
```

**Result: `10.0.0.0/31` contains 2 IP addresses:**

```text
10.0.0.0
10.0.0.1
```

![Manual binary marking and addition for /31](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/manual-cidr-31.png)

### Example 3: `10.0.0.0/30`

For `/30`, **30 bits are fixed**, while the **31st and 32nd bits are available to change**.

**Step 1 — Mark the last octet:**

```text
0 0 0 0 0 0 1 1
            ^ ^
       Two changeable bits
```

Here, the last two `1`s represent the two positions that can change within the block.

**Step 2 — Add 1 in binary:**

```text
  0 0 0 0 0 0 1 1
+ 0 0 0 0 0 0 0 1
-----------------
  0 0 0 0 0 1 0 0
```

The addition takes place from right to left. The first `1 + 1` produces `10`, so a carry is passed to the next bit. At the next position, the existing `1` plus the carry also produces `10`. The carry moves into the `2^2` position.

**Step 3 — Calculate the place value:**

```text
00000100 = 2^2 = 4
```

**Result: `10.0.0.0/30` contains 4 IP addresses:**

```text
10.0.0.0
10.0.0.1
10.0.0.2
10.0.0.3
```

![Manual binary marking and addition for /30](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/manual-cidr-30.png)

## Why the Addition Works: Offset and IP Distribution

An **offset** is the number of positions from the first address in a block. The first address has offset `0`.

For `/30`, the two changeable bits can take all four combinations:

| Last two bits | Complete last-octet binary | IP address | Offset |
|---|---|---|---:|
| `00` | `00000000` | `10.0.0.0` | 0 |
| `01` | `00000001` | `10.0.0.1` | 1 |
| `10` | `00000010` | `10.0.0.2` | 2 |
| `11` | `00000011` | `10.0.0.3` | 3 |

The highest offset is `3`, but there are **4 addresses**, because the first address at offset `0` also counts. The manual technique produces the same result directly:

```text
Changeable-bit marking:  00000011
Add binary 1:          + 00000001
                        --------
Result:                  00000100 = 2^2 = 4 addresses
```

The same logic applies to all three examples:

| CIDR | Highest offset (binary marking) | Highest offset (decimal) | Add 1 | Total IPs |
|---|---|---:|---:|---:|
| `/32` | `00000000` | 0 | `0 + 1` | **1** |
| `/31` | `00000001` | 1 | `1 + 1` | **2** |
| `/30` | `00000011` | 3 | `3 + 1` | **4** |

![Distribution of the addresses within /32, /31 and /30](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/cidr-address-distribution.png)

The next **equal-sized** CIDR block begins at `10.0.0.1/32`, `10.0.0.2/31`, or `10.0.0.4/30`, respectively.

## Comparison with MXToolbox Subnet Calculator

The [MXToolbox Subnet Calculator](https://mxtoolbox.com/subnetcalculator.aspx) displays information about an entered CIDR block. Its output includes the fields **CIDR IP Range**, **IPs in Range**, **Mask Bits**, and **Subnet Mask**.

To compare the manual result with the calculator:

1. Open the MXToolbox Subnet Calculator.
2. Enter `10.0.0.0/32` and run the calculation.
3. Check **IPs in Range** and **CIDR IP Range**.
4. Repeat with `10.0.0.0/31` and `10.0.0.0/30`.
5. Compare the results with the manual calculations above.

### Comparison of the three examples

| CIDR entered | Manual result using binary `+1` | Expected **IPs in Range** | Calculated **CIDR IP Range** | Subnet mask |
|---|---|---:|---|---|
| `10.0.0.0/32` | `00000000 + 1 = 00000001 = 1` | **1** | `10.0.0.0 - 10.0.0.0` | `255.255.255.255` |
| `10.0.0.0/31` | `00000001 + 1 = 00000010 = 2` | **2** | `10.0.0.0 - 10.0.0.1` | `255.255.255.254` |
| `10.0.0.0/30` | `00000011 + 1 = 00000100 = 4` | **4** | `10.0.0.0 - 10.0.0.3` | `255.255.255.252` |

**Verification note:** The table gives the mathematically calculated results expected for those inputs and follows the fields documented on MXToolbox. It is **not** presented as a screenshot or a claim that all three private-address queries were successfully captured live.

**Important distinction:** **IPs in Range** refers to the **total number of addresses**, not necessarily the number that can be assigned to ordinary hosts. For example, a conventional `/30` subnet has 4 total addresses and usually 2 usable host addresses. A `/31` is commonly used for point-to-point links, where both addresses can be used as endpoints.

## Summary

The manual calculation demonstrates how CIDR determines the number of changeable bits and how these bits determine the number of IP addresses. Using the final octet:

```text
/32:  00000000 + 1 = 00000001 = 2^0 = 1 IP
/31:  00000001 + 1 = 00000010 = 2^1 = 2 IPs
/30:  00000011 + 1 = 00000100 = 2^2 = 4 IPs
```

**Key point:** The `1`s in the original marking indicate the **bits available to change**. When binary `1` is added to that marking, the place value of the result gives the **total number of IP addresses** in the CIDR block.
