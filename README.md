<p align="center">
  <img src="https://github.com/user-attachments/assets/0650f129-d398-4a5c-a651-6c93819db28f" width="100%" alt="CMP Pogo">
</p>

<br>

## ⚡ What is CMP Pogo?

**A 3D-printable, solderless pogo-pin jig for the NVIDIA CMP 170HX.**

CMP Pogo makes it easier to connect a Raspberry Pi Pico to the NVIDIA CMP 170HX for voltage-glitching experiments, without soldering directly to the GPU.

The jig keeps the spring-loaded pogo pins aligned with the contact points on the board, while a separate bracket holds the Raspberry Pi Pico in place.

<p align="center">
  <a href="https://github.com/Sacha-FALL/CMP-Pogo/releases/latest/download/Zipped-3D-Parts.zip"><img src="https://img.shields.io/badge/Download_STL-238636?style=for-the-badge&amp;logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNmZmYiIHN0cm9rZS13aWR0aD0iMi4yIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxwYXRoIGQ9Ik0xMiAzdjEybS01LTUgNSA1IDUtNU00IDE2djRoMTZ2LTQiLz48L3N2Zz4%3D" alt="Download STL files"></a>
  <a href="https://cmppogo.com/"><img src="https://img.shields.io/badge/Buy_the_Kit-003087?style=for-the-badge&amp;logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNmZmYiIHN0cm9rZS13aWR0aD0iMi4yIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxwYXRoIGQ9Ik0yIDNoM2wzIDEzaDEybDItMTBINiIvPjxjaXJjbGUgY3g9IjkiIGN5PSIyMSIgcj0iMSIvPjxjaXJjbGUgY3g9IjE5IiBjeT0iMjEiIHI9IjEiLz48L3N2Zz4%3D" alt="Buy the CMP Pogo kit"></a>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/2501b646-2d18-4548-8ea3-db08c01f84d1" width="32%" alt="CMP Pogo - Unwired">
  <img src="https://github.com/user-attachments/assets/6af8f253-be40-4958-96b1-1e756bdb8d56" width="32%" alt="CMP Pogo - Wired">
  <img src="https://github.com/user-attachments/assets/1a554700-2756-43ab-afba-409479d45383" width="32%" alt="CMP Pogo - Installed">
</p>

<br>

## ⚙ Assembly Guide

The video below walks you through the assembly and installation of CMP Pogo, whether you're using the physical kit or printing your own parts.

▶ Watch the Assembly Guide (GitHub Low Quality)

https://github.com/user-attachments/assets/596097d4-08ef-419e-b580-466dd6174e11


<br>

<p align="center">
  <a href="https://youtu.be/m7gvu6qjjNU">
    <img src="https://img.shields.io/badge/YouTube-Watch_in_4K-1F6FEB?style=for-the-badge&logo=youtube&logoColor=white&labelColor=21262D" alt="Watch in 4K on YouTube">
  </a>
</p>

<details>
<summary><strong>📍 Contact Points & Alignment Guide</strong></summary>

<br>

### Contact Points

The image below shows the exact contact points used by CMP Pogo on the NVIDIA CMP 170HX.<br>
*The color coding matches the jumper wires used in the assembly video.*
<img width="3208" height="1812" alt="CMP-170HX-Contact-Points" src="https://github.com/user-attachments/assets/5eb7abe9-4bdb-4cab-9f44-d77dbe1ed6e6" />
<br><br>

### Pogo Pin Alignment

The jig allows for a small amount of movement before the mounting screws are fully tightened. This makes it easier to fine-tune the position of the pogo pins and align them with their respective contact pads, as demonstrated below.
<p align="left">
  <img width="60%" alt="CMP-Pogo-Contact-Alignment" src="https://github.com/user-attachments/assets/e3944fbd-d2f1-425a-85ac-7ada13f0257d" />
</p>

<br><br>

### Close-up Views

The following close-up views show how the pogo pins should sit once properly aligned.
**PEX_RST_BUF\*, I2C_SDA & I2C_SCL**

Top and rear views of the three upper contact points.
<p align="left">
  <img width="48%" alt="CMP-Pogo-Contacts-Top-View" src="https://github.com/user-attachments/assets/c90d48ab-7cb4-4299-9aac-0707619506da" />
  <img width="48%" alt="CMP-Pogo-Contacts-Rear-View" src="https://github.com/user-attachments/assets/35876ad9-3203-489c-aacb-42665384402a" />
</p>
<br><br>

**NVVDD (Optional)**

Only required if you want to monitor NVVDD.

*(The tip may appear rounded in the photo due to the viewing angle.)*
<p align="left">
  <img width="48%" alt="CMP-Pogo-Contact-NVVDD" src="https://github.com/user-attachments/assets/94373b65-628b-422a-b05a-95480985675b" />
</p>
<br><br>

**GND**

GND is the easiest contact to align, as the pogo pin makes contact directly with the metal heatsink retention bracket. No precise positioning is required here.
<p align="left">
  <img width="48%" alt="CMP-Pogo-Contact-GND" src="https://github.com/user-attachments/assets/f481ffe8-7bbf-41b3-bfaf-3c1f87f850cc" />
</p>

</details>




<br>

## 💾 Download STL Files

CMP Pogo consists of three 3D-printed components.

| File | Description |
| --- | --- |
| `Base.stl` | The main body of the jig, which holds the pogo pins in position. |
| `Case.stl` | A mounting bracket for the Raspberry Pi Pico. |
| `Wase.stl` | A spacer that provides clearance between the Base and the GPU. |

 <a href="https://github.com/Sacha-FALL/CMP-Pogo/releases/latest/download/Zipped-3D-Parts.zip"><img src="https://img.shields.io/badge/Download_STL-238636?style=for-the-badge&amp;logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNmZmYiIHN0cm9rZS13aWR0aD0iMi4yIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxwYXRoIGQ9Ik0xMiAzdjEybS01LTUgNSA1IDUtNU00IDE2djRoMTZ2LTQiLz48L3N2Zz4%3D" alt="Download STL files"></a>

> [!NOTE]
> The models were designed and tested for resin printing. FDM printing should also be possible, although minor adjustments may be needed, particularly to the size of the holes, depending on your printer and settings.

The original CMP Pogo designs (`Base.stl` and `Wase.stl`) are provided for **noncommercial use** under the [CC BY-NC-ND 4.0 license](LICENSE).

`Case.stl` is based on the [Raspberry Pi Pico Case](https://www.printables.com/model/143745-raspberry-pi-pico-case) by **GrevTech**, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), and has been modified for CMP Pogo.

<br>

## 🎁 Get the Physical Kit

If you don't have access to a 3D printer or would prefer to receive the printed parts and accessories together, a physical CMP Pogo kit is also available.

[![Buy the CMP Pogo Kit](https://img.shields.io/badge/Official_Website-Buy_the_Kit-003087?style=for-the-badge&labelColor=21262D&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNmZmYiIHN0cm9rZS13aWR0aD0iMi4yIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxwYXRoIGQ9Ik0yIDNoM2wzIDEzaDEybDItMTBINiIvPjxjaXJjbGUgY3g9IjkiIGN5PSIyMSIgcj0iMSIvPjxjaXJjbGUgY3g9IjE5IiBjeT0iMjEiIHI9IjEiLz48L3N2Zz4%3D)](https://cmppogo.com/)

### What's Included
| Quantity | Component |
| :---: | --- |
| 1 | **Base** — Main pogo-pin holder |
| 1 | **Case** — Raspberry Pi Pico mounting bracket |
| 8 | **Wase** — Support spacers |
| 5 | **Dupont jumper wires** (10 cm) with pogo pins pre-installed |
| 5 | **Dupont jumper wires** (10 cm) without pogo pins |
| 5 | **Additional P75-B1 pogo pins** |
| 4 | **M2.5 × 16 mm Torx T8 screws** |

See the PayPal checkout page for current pricing and ordering details.

<br>

## 🔧 How It Works

Pogo pins are small spring-loaded contacts: pressed against a contact point, they make a temporary electrical connection, so nothing needs to be soldered to the GPU.

The **Base** holds and guides the pogo pins so they line up with selected points on the CMP 170HX PCB. **Wase** spacers sit between the **Base** and the GPU to provide clearance, and the screws secure the fixture. The separate **Case** holds the Raspberry Pi Pico, keeping the controller attached to the assembly so the setup stays compact and easy to remove. Dupont jumper wires connect the contacts to the Pico.

*With a Raspberry Pi Pico that already has pin headers installed, the entire assembly can be completed without soldering.*

> [!WARNING]
> Incorrect wiring or contact placement can damage your hardware. Always double-check the alignment and electrical connections before powering on your equipment.

<br>

## 🤝 Contributing & License

Have an idea for an improvement? Please [open an issue](../../issues) first to discuss your suggestion.

Pull requests can be considered under the limited contribution permission and rights-grant process described in [CONTRIBUTING.md](CONTRIBUTING.md).

The original CMP Pogo designs (`Base.stl` and `Wase.stl`) and original documentation are licensed under [Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International (CC BY-NC-ND 4.0)](https://creativecommons.org/licenses/by-nc-nd/4.0/). See [LICENSE](LICENSE).

The CC BY-NC-ND license does **not** grant commercial rights or the right to publicly distribute adaptations of the material it covers. Permission for commercial uses or distribution of modified versions must be requested separately from the project owner. Any special permission to submit a contribution is limited to that submission process.
