## Experiment 3: Flanged Coupling
## 1. Aim
To study the construction and function of a flanged (rigid) coupling from its assembly drawing.
To identify the parts, their materials, and their main dimensions from the parts list.
To calculate the design torque of the coupling by checking each failure mode: torsion of the shaft, torsion of the hub, shear and crushing of the key, and shear of the bolts.
To compare the calculated design torque with a torque measured on a test rig.
## 2. Apparatus

Hardware

Flanged coupling assembly: two shafts (1), two flanges (2 and 3), four bolts with nuts (4), two keys (5)
Torsion testing rig or torque wrench with a torque transducer (for the optional test)
Vernier caliper (0.02 mm least count) and micrometer (0.01 mm)
Steel rule and a tachometer (to note the shaft speed)

Software

Python 3.8 or later (standard library only)
Git and GitHub for version control

Materials (from the parts list)

Sl. No.	Name	Material	Qty
1	Shaft	MS	2
2	Flange	CI	1
3	Flange	CI	1
4	Bolt + nut	MS	4
5	Key	MS	2

MS = mild steel, CI = cast iron

## 3. Theory

A flanged coupling joins two shafts end to end so that they rotate together. Each shaft is fitted with a flange (hub) that is keyed to the shaft. The two flanges are bolted together, and the bolts carry the torque from one flange to the other. The keys carry the torque from each shaft into its flange.

Torque flows through four paths, and each one can fail:

Failure mode	Formula	Terms
Shaft in torsion	T = τ × π d³ / 16	d = 50 mm
Hub in torsion	T = τ × π (D⁴ − d⁴) / (16 D)	D = 96 mm, d = 50 mm
Key in shear	T = τ × b × l × d / 2	b = 14, l = 76, d = 50 mm
Key in crushing	T = σc × (h / 2) × l × d / 2	h = 5 mm
Bolts in shear	T = n × τ × (π/4) × d_b² × (PCD / 2)	n = 4, d_b = 16 mm, PCD = 196 mm

The design torque is the smallest of these capacities. The power transmitted at speed N is P = T × 2πN / 60.

Dimensions read from the drawing (mm)
![Uploading image.png…]()


Shaft diameter: 50 (φ50), keyway 14 × 5, key length 76, key taper 1:100
Hub outer diameter: 96 (φ96), hub length 44 on one flange and 30 on the other
Flange thickness: 30 on the flange with the recess, and 20 on the spigot side (the 5 mm step is a register recess)
Bolts: 4 holes, dia 16, equally spaced
Bolt circle diameter: 196 (φ196 in the end view)
Flange outer diameter: 192 in the side view and 208 in the end view (see the note at the end)

Assumed allowable stresses (MPa): τ_shaft = 60 (MS), τ_hub = 40 (CI), τ_key = 50 (MS), σc_key = 100 (MS), τ_bolt = 60 (MS). Replace these with values from your textbook or instructor's data sheet if they differ.

Assumed speed: 1440 rpm. Replace it with the speed of your test or of the system the coupling serves.

## 4. Procedure

Part A: Drawing study

Identify the two shafts, the two flanges, the four bolts, and the two keys.
Record the main dimensions in a table (Section 3).
Note how the joint is assembled: each key sits in the keyway of its shaft and hub, and the bolts pass through the holes in both flanges.

Part B: Analytical design (Python)

Clone the repository and run python flanged_coupling.py.
The program computes the five torque capacities, identifies the governing mode, calculates the transmitted power, and computes the margin of each mode.
Results are printed to the console and saved to results/flanged_coupling_results.csv.

Part C: Physical torque test (optional, lab)

Measure the shaft diameter and the bolt diameter with a micrometer at three locations each, and record the means.
Assemble the coupling: fit each key in its keyway, slide each flange onto its shaft, align the bolt holes, and tighten the four bolts evenly.
Clamp one shaft in the fixed support of the rig and connect the other to the torque transducer.
Apply the torque gradually at a constant rate and record the torque at which slip, key failure, or bolt failure occurs.
Repeat the test three times and record the readings.
Enter the mean failure torque (in N·m) in the script (MEASURED_TORQUE_NM) and run it to compute the deviation.

Part D: Analysis

Compare the design torque with the measured failure torque.
Identify which component failed in the test (for example, the key sheared or crushed, or a bolt yielded) and compare it with the governing mode.
Discuss the reasons for any difference, such as friction at the flange faces, which the calculation does not include.
## 5. Output:
<img width="1600" height="1000" alt="image" src="https://github.com/user-attachments/assets/63c515e6-8a31-44aa-a00e-8b916ffa6ac7" />

## 8. Conclusion

The flanged coupling can safely transmit a torque of about 475 N-m, which corresponds to about 71.6 kW at 1440 rpm. Key crushing governs the design. The shaft, hub, and bolts all have adequate margin.
