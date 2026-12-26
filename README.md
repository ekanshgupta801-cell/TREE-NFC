Tree NFC Card


Overview & Design Choices

This custom PCB card is designed to slot into my Tree shaped Christmas ornament, allowing the host to do a wide range of things such as

1)Accessing Family Christmas Photos by tapping the ornament with their phone
2)Tapping the phone on the ornament discretely to begun Christmas music

The Chip works via an onboard copper NFC antenna and an NXP NT3H2111W0FHKH tag IC. During the circuit design process, I used the chip's energy-harvesting output—paired with a 220 nF decoupling capacitor (C1) and a 47 Ω current-limiting resistor (R1), to illuminate an 0805 SMD indicator LED (D1) directly from the phone's RF field. For the visual layout in KiCad. The Most challenging part was designing a compact layout for the chip.

Bill of Materials (BOM) & JLCPCB Cost Breakdown

The table below lists the components from the project BOM alongside estimated JLCPCB manufacturing and assembly pricing for a standard batch of 5 PCBs:

Designator	Part / Value	Footprint	LCSC Part #	Qty / Board	Est. Unit Cost (USD)	Total (5 Boards)
U1
	NXP NT3H2111W0FHKH (NFC Tag IC)	NXP_SOT902-3_XQFN-8_1.6x1.6mm_P0.5mm	C710403	1	~$0.55	~$2.75
C1
	220nF Ceramic Capacitor	0603	[Basic LCSC Part]	1	~$0.01	~$0.05
R1
	47Ω Resistor	0603	[Basic LCSC Part]	1	~$0.01	~$0.05
D1
	Indicator LED	0805	[Basic LCSC Part]	1	~$0.02	~$0.10
Bare PCB
	2-Layer FR-4 (85.6 × 54 mm)	—	—	5 pcs	~$0.40–$2.00	$[Enter PCB Quote]
PCBA & Fees
	Economic SMT Assembly + Extended Part Fee (C710403) + Shipping	—	—	—	—	$[Enter PCBA + Shipping]
Grand Total
	Complete Order (5 Assembled Cards)	—	—	5	—	$[Enter Checkout Total]


### Schematic Editor
![Schematic View](schematic.png)

### PCB Layout Editor
![PCB Layout View](pcb-layout.png)

### 3D Viewer Render
![3D Render View](3d-viewer.png)

The PCB is meant to slot into the depression pictured below:

###Slot
![3D Render View](Slot.png)

Refer to the following Printable link for the model:

https://www.printables.com/model/1979385-nfc_tree
