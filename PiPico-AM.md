# Step By Step PiPico AM

## Below is a step‑by‑step build guide. You’ll use five breadboards, one per module. After the assembly instructions you’ll find a separate CSV‑format BOM for each module.

---

## Tools & Materials You’ll Need

* 5 × standard half‑size solderless breadboards
* Jumper wires (various colors)
* Wire strippers/cutters, small flat‑head screwdriver (for trimmer caps/pots)
* Digital multimeter
* 12 V ⎓, ≥4 A DC power supply with barrel‑jack connector
* USB micro‑B cable (for programming Pico)
* PC with MicroPython/C SDK toolchain installed

---

## Module 1: Power Supply (Breadboard #1)

1. **Mount the 5 V regulator** (e.g. LM2596 buck or 7805) straddling the center gap.
2. **Wire VIN**: connect your 12 V barrel‑jack positive to the regulator VIN pin.
3. **Wire GND**: connect barrel‑jack negative to the regulator GND pin and to the breadboard’s “−” power rail.
4. **Decouple**: place a 100 µF electrolytic across 12 V→GND at the jack, and 0.1 µF ceramic close to the regulator input.
5. **Output caps**: put 10 µF electrolytic from 5 V→GND at the regulator output and 0.1 µF ceramic right at the 5 V pin.
6. **Distribute rails**: connect the regulator’s 5 V output to the breadboard’s “+” power rail.

*Test:* measure 5 V on the “+” rail with respect to “−”.

---

## Module 2: Audio Interface (Breadboard #2)

1. **Supply rails**: link this board’s “+” rail to the 5 V rail from Module 1; link “−” to GND.
2. **Audio jack**: mount a mono 3.5 mm jack. Its tip goes through a **4.7 µF AC‑coupling capacitor** to the next stage; sleeve to GND.
3. **Level pot**: insert a 10 kΩ potentiometer. One end to the jack tip before the cap, the other to GND; wiper to the cap.
4. **Bias network**: after the cap, tie the audio node to +3.3 V through a 100 kΩ resistor and to GND through a 100 kΩ resistor.
5. **LP filter**: from the biased node put a 3.3 nF NP0 cap to GND; optionally add a 10 kΩ series resistor before the cap.
6. **Output header**: wire the filtered, biased audio node to a 3‑pin header: (Audio → RP2040 ADC pin, +3.3 V, GND).

---

## Module 3: RP2040 Microcontroller (Breadboard #3)

1. **Mount Pico/RP2040 dev board** across the center gap so its pins straddle both rails.
2. **Power**: connect its VSYS/5 V pin to the board’s “+” rail and any GND pin to “−”.
3. **ADC in**: link the header from Module 2 to the Pico’s ADC0 (GP26) pin and GND.
4. **RF out**: choose a free GPIO (e.g. GP18) for PWM/PIO carrier output; run a 100 Ω series resistor from that pin to a 0.1 µF coupling cap. The other side of the cap will go to the RF module.
5. **Programming**: keep the micro‑USB port accessible for firmware uploads.

*Firmware:* install code that sets up ADC→DMA→PWM (or PIO) as per the design above.

---

## Module 4: RF Amplifier (Breadboard #4)

1. **Rails**

   * Tie the breadboard’s **“+”** to your **12 V** supply.
   * Tie the **“–”** to ground.

2. **Place Q1 (BS170)**

   * **Source** pin → **GND (–)** rail.
   * **Drain** pin → node “D” (see below).
   * **Gate** pin → node “G” (see below).

3. **Gate Drive**

   * From your RP2040 RF‑out coupling cap wire, run a jumper to a **100 Ω resistor (R4)**, then to the **Gate (G)** of Q1.
   * Add a **100 kΩ pulldown (R5)** from **Gate (G)** → **GND** to ensure Q1 stays off when RP2040 is idle.

4. **DC Feed & Decoupling**

   * Put the **100 µH RF choke (L1)** between **+12 V rail** → **Drain (D)** of Q1.
   * Place the **0.1 µF ceramic cap (C4)** from **Drain (D)** → **GND** to shunt any RF to ground at the transistor.

5. **Output Node “D”**

   * The **Drain (D)** node now carries your high‑power, PWM‑modulated carrier.
   * That node is **the input** to your **Module 5 matching/tuning network** (loading coil + tuning cap + antenna).

   <br>

When Q1 switches on, current flows from **+12 V → L1 → Drain → Q1 → GND**, exciting the tuned network in Module 5.  The coil+cap filter on that network converts the pulses back into a sine‑wave AM signal.



---

## Module 5: Output Matching & Harmonic Filter (Breadboard #5)

1. **Loading coil**: wind \~200 µH on an air‑core form. Mount it so one end goes to the RF module’s collector node (after choke).
2. **Variable cap**: connect the other end of the coil to one lug of a 20–240 pF variable capacitor; the other lug goes to GND.
3. **Pi‑filter** (optional for extra harmonic suppression):

   * Add a 220 pF NP0 from collector node to GND.
   * Add a 220 pF NP0 from the coil‑cap junction (antenna feed) to GND.
4. **Antenna**: connect your 3 m wire to the coil‑cap junction. Keep any ground lead minimal.

*Tuning:* with the Pico transmitting a carrier, adjust the variable capacitor for maximum RF voltage (or field meter reading).

---

# Bill of Materials (CSV)

### Module 1 – power\_supply\_bom.csv

```csv
Ref,Quantity,Part,Value,Notes
J1,1,DC barrel jack,,12 V input
C1,1,Electrolytic cap,100 µF/25 V,Input decouple
C2,1,Ceramic cap,0.1 µF,Input decouple
U1,1,5 V regulator module,LM2596 or 7805,
C3,1,Electrolytic cap,10 µF/16 V,Output decouple
C4,1,Ceramic cap,0.1 µF,Output decouple
```

### Module 2 – audio\_interface\_bom.csv

```csv
Ref,Quantity,Part,Value,Notes
J2,1,3.5 mm mono jack,,
C1,1,Non‑polarized electrolytic,4.7 µF/16 V,AC‑coupling
RV1,1,Potentiometer,10 kΩ,Audio level
R1,1,Resistor,100 kΩ,Bias to +3.3 V
R2,1,Resistor,100 kΩ,Bias to GND
C2,1,C0G ceramic,3.3 nF,LPF
Header1,1,Pin header,3‑pin,To Pico ADC/GND/3.3 V
```

### Module 3 – microcontroller\_bom.csv

```csv
Ref,Quantity,Part,Value,Notes
U2,1,RP2040 dev board,Raspberry Pi Pico,
R3,1,Resistor,100 Ω,Series to base
C3,1,Ceramic cap,0.1 µF,RF drive coupling
Wires,assorted,Jumper wires,,To modules
Cable1,1,USB cable,USB‑Micro B,Programming
```

### Module 4 – rf\_amplifier\_bom.csv

```csv
Ref,Quantity,Part,Value,Notes
Q1,1,N‑channel MOSFET,BS170_D26Z,Source→GND, Drain→output network
R4,1,Resistor,100 Ω,Gate series resistor
R5,1,Resistor,100 kΩ,Gate pulldown to GND
L1,1,RF choke,100 µH,+12 V→Drain isolation
C4,1,Ceramic cap,0.1 µF,Drain decouple

```

### Module 5 – matching\_network\_bom.csv

```csv
Ref,Quantity,Part,Value,Notes
L2,1,Air‑core coil,~200 µH,Loading coil
C5,1,Variable capacitor,20–240 pF,Tuning
C6,1,NPO ceramic cap,220 pF,Harmonic filter
C7,1,NPO ceramic cap,220 pF,Harmonic filter
J3,1,Screw terminal,,Antenna output
```

---

Once all five breadboards are built and connected (power → audio → Pico → RF amp → matching network → antenna), upload the firmware to the Pico, tune the coil/cap for your desired AM frequency, feed in line‑level audio, and you’re on the air—fully Part 15‑compliant!
