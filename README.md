# 1.Design-implement-and-simulation-of-Inverting-noninverting-and-Differential-amplifier

**AIM:**
To design , implement and simulate  an inverting, non- inverting and differential amplifiers

**APPARATUS  and SOFTWARE REQUIRED:**
S.No	Name of the Apparatus	Range	Quantity
1.	Function Generator	3 MHz	1
2.	DSO	30 MHz	1
3.	Dual RPS	(0 – 30) V	1
4.	Op-Amp	µA741	1
5.	Bread Board		1
6.	Resistors	1K,10K	2
7.	Connecting wires and probes	As required	
8.  LT SPICE software

**THEORY:**
Op-amp in open-loop configuration has a very few application because of its enormous open-loop gain. Controlled gain can be can be achieved by taking a part of output signal to the input with the help of feedback. This is called as Closed- Loop Configuration. The three basic types of closed-loop amplifier configuration are:
1.	Inverting amplifier.
2.	Non-inverting amplifier.
3.	Differential amplifier.
The entire configuration can be operated with either AC or DC input.

**INVERTING AMPLIFIER:**
This is the most widely used op-amp. Here, the output voltage Vo is feedback to the inverting input terminal through the Rf – R1 network. The negative sign in gain indicates the phase shift of 180ο.
The circuit closed-loop voltage gain is Avcl= -RF / R1

**NON - INVERTING AMPLIFIER:**
If signal is applied to the non-inverting input terminal of op-amp without inverting the input signal such a circuit is called non-inverting amplifier. Here the output is feedback to the inverting input terminal. The phase shift of input signal does not occur in non-inverting terminal.
The circuit closed-loop voltage gain is ACL = 1 + ( RF / R1)

**DIFFERENTIAL AMPLIFIER**
A circuit that amplifies that amplifies the difference between two input signals is called as differential amplifier. It is useful in instrumentation amplifier. If the two input signals are the same, the output should be zero. Differential amplifier with a single op-amp has the exact gain of an inverting amplifier and it is given as
𝐴	= 	𝑉𝑜/(V2-V1) = −𝑅𝑓/R1

**DESIGN:**

**Inverting amplifier:**
    Gain is     A = -Rf/R1
        Take  A = 10
        Rf =10 R1
        Choose R1 = 1kΩ, Rf=10kΩ
        
**Non inverting amplifier:**
    Gain is    A = 1+ Rf/R1
      Take A = 2
      Rf = R1
      Choose Rf = 10kΩ, R1=10kΩ
      
**Differential amplifier**
  Gain is 𝐴=	𝑉𝑜/(𝑉1− V2)= − 𝑅𝑓/𝑅1
Take  A = 10
 Rf =10 R1
Choose R1 = 1kΩ, Rf=10kΩ

**PROCEDURE:**
**Inverting and Non-inverting amplifier:**
1.	Select R1 as a constant value and choose a value of Rf.
2.	Connect the circuit as per as the circuit diagram.
3.	Apply the constant amplitude input voltage to the circuit.
4.	Measure the output voltage amplitude for different value of V1 from DSO.
5.	Calculate the practical Voltage for different value of V1& compare it with theoretical output.
6.	Practical gain & theoretical voltage should be approximately equal.
7.	Plot the graph of the input wave versus output wave for any one practical case.
   
** Differential amplifier:**
1.	Select the value of R1, R2, R3 & Rf such that R1=R2 and R3=Rf.
2.	Connect the circuit as per as the circuit diagram.
3.	Provide constant input voltage Vin1 to Non-inverting terminal of op-amp through R1 & constant input voltage Vin2 to inverting terminal of op-amp through R2.
4.	Measure the output voltage using DSO.
5.	Calculate the theoretical Vo and compare it with practical Vo.
6.	Practical output & theoretical calculation should be approximately equal.
7.	Plot the graph of the input wave versus output wave for any one practical case.
 
**PIN DIAGRAM:**
https://github.com/harishrh887/1.Design-implement-and-simulation-of-Inverting-noninverting-and-Differential-amplifier
**INVERTING AMPLIFIER:**
  **CIRCUIT DIAGRAM**
<img width="1600" height="842" alt="WhatsApp Image 2026-12-08 at 3 15 04 PM" src="https://github.com/user-attachments/assets/a2aa9a57-c6ea-491b-80b5-ea4e2e6a77b1" />


  **MODEL GRAPH:**
<img width="1600" height="660" alt="WhatsApp Image 2026-12-08 at 3 15 23 PM" src="https://github.com/user-attachments/assets/fb40f3f2-bef6-42d5-b31d-7f5869fee831" />
<img width="1201" height="1600" alt="WhatsApp Image 2026-12-08 at 3 17 17 PM" src="https://github.com/user-attachments/assets/c723a760-540b-4ab1-ab2f-40b71401ffe8" />


  **TABULATION:**
 <img width="1200" height="1600" alt="WhatsApp Image 2026-12-08 at 3 15 46 PM" src="https://github.com/user-attachments/assets/ddcd2fa9-b56f-4a5b-a1a2-870413b6fdca" />


**MODEL CALCULATION:**
<img width="1600" height="747" alt="WhatsApp Image 2026-12-08 at 3 17 42 PM" src="https://github.com/user-attachments/assets/7c784bdb-41b1-4dab-a4ab-45a9a2a1b8ec" />

**NON INVERTING AMPLIFIER:**
  **CIRCUIT DIAGRAM**
<img width="1600" height="690" alt="WhatsApp Image 2026-12-08 at 3 21 38 PM" src="https://github.com/user-attachments/assets/fd941497-011b-4fc2-82a3-7008fcd02fef" />


  **MODEL GRAPH:**
<img width="1600" height="694" alt="WhatsApp Image 2026-12-08 at 3 21 57 PM" src="https://github.com/user-attachments/assets/201efdfc-b811-4249-b24c-3a212dab9c6a" />
<img width="1412" height="1600" alt="WhatsApp Image 2026-12-08 at 3 22 21 PM" src="https://github.com/user-attachments/assets/94331ccc-341e-475a-8f1d-eeecf851eaf3" />


  **TABULATION:**
<img width="1600" height="1298" alt="WhatsApp Image 2026-12-08 at 3 22 51 PM" src="https://github.com/user-attachments/assets/a25bb060-4fa8-4abc-9591-9c635fae62e7" />

  **DIFFERENTIAL AMPLIFIER:**
  **CIRCUIT DIAGRAM**
<img width="1600" height="1054" alt="WhatsApp Image 2026-12-08 at 3 26 50 PM" src="https://github.com/user-attachments/assets/74360e65-6541-46a4-968f-eb75212c3725" />


  **MODEL GRAPH:**
<img width="1600" height="1070" alt="WhatsApp Image 2026-12-08 at 3 27 46 PM" src="https://github.com/user-attachments/assets/b43ba12c-7cdf-4273-9568-8c37521bfb04" />
<img width="1350" height="1600" alt="WhatsApp Image 2026-12-08 at 3 28 06 PM" src="https://github.com/user-attachments/assets/a83e9869-fbb7-440f-874d-aa7761d77495" />


  **TABULATION:**
<img width="1600" height="1186" alt="WhatsApp Image 2026-12-08 at 3 28 37 PM" src="https://github.com/user-attachments/assets/e83c915b-bdc8-4e3b-9a94-1ba8ff01c4f6" />

**LT-SPICE Tool:PROCEDURE:**
•	Double click on LT-Spice icon.
•	New schematic window open.
•	Pick and paste the required component from the library and draw the circuit diagram .
•	Complete the connection.
•	Save the file by giving file name.
•	Click on the run option ->click advanced open ->select Ac analysis->enter the amplitude time delay stop time value.
•	Click on the run option ->simulation window opens->place the probe ->output graph is obtained.
 
  **LT SPICE**
  **CIRCUIT and Waveform**
    **Inverting amplifier**
  
  <img width="701" height="411" alt="Screenshot 2026-10-16 212446" src="https://github.com/user-attachments/assets/d2fc2e57-c173-4363-8554-19943eb78f5f" />
  <img width="1898" height="375" alt="Screenshot 2026-10-16 210400" src="https://github.com/user-attachments/assets/70f08863-f585-4d25-9b1f-85f821c7e438" />


  **Non inverting amplifier**
  
  <img width="430" height="388" alt="Screenshot 2026-10-16 212401" src="https://github.com/user-attachments/assets/73ab716f-5831-477b-b9f8-cb51c962e372" />
  <img width="1900" height="359" alt="Screenshot 2026-10-16 212607" src="https://github.com/user-attachments/assets/6c50170c-373f-401a-b350-645cdda413b3" />

  **Differential amplifier**
  
<img width="571" height="255" alt="Screenshot 2026-10-17 092859" src="https://github.com/user-attachments/assets/fce3a9cd-e1b3-4b7c-838e-675662e3a296" />
<img width="1903" height="373" alt="Screenshot 2026-10-17 092831" src="https://github.com/user-attachments/assets/820538d5-22f3-4f6d-8af3-af82f3704aad" />


**RESULT:**
Thus the Inverting, Non-Inverting and Differential Amplifiers are designed and simulated performance was successfully tested using op-amp IC 741 and LT SPICE.
 






