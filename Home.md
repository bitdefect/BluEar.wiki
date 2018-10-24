System Requirements for BlueEar 
------
- Linux-based PC (Ubuntu 14.04)
- For PC hardware, it is recommended to use: A) Core i5 or i7; B) Abundant RAM space (6 GB or more); C) SSD hard drive is better (regular hard drive is fine; you may need to check); and D) Fast USB bus (You are going to use two Ubertooth devices, so make sure each one is connected to a fast USB bus). 
- You need to open two terminals on your Linux. You run the scout (sudo mode) on one terminal and the snooper (sudo mode) on the other terminal. Both programs will have a shared memory segment (you don't need to take care of this).

FAQ
-----
- Can I use BlueEar to capture EDR (Enhanced Data Rate) packets? The answer is two parts: Yes, BlueEar can capture only headers of EDR packets because headers of EDR packets are modulated with GFSK scheme. No, BlueEar cannot demodulate payloads of EDR packets. This is because of the limitation imposed by Ubertooth hardware. That is, Ubertooth radio only supports GFSK modulation/demodulation scheme. It doesn't support DPSK or QDPSK, which is the modulation scheme used for EDR packets. However, as a proof of the concept, BlueEar works fine.
- Note about running BlueEar. It is recommended to run BlueEar on a dedicated PC. This dedicated PC should not be a part of the Bluetooth link that is targeted by BlueEar.
 
