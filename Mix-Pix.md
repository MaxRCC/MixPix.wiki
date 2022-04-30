**Abstract**


We propose a development of a mixed signal circuit, which processes signals from (CMOS) image sensors in both analog and digital domains in order to perform face recognition. The circuit has three cores: (1) an analog preprocessor, (2) a digital ringed local binary patterns generator (RLBP) and (3) a digital coprocessor, which classifies patterns. The principal advantage of the circuit is that it calculates the local differences between adjacent pixels using analog technique for the whole sensor array simultaneously during the image capture, which significantly reduces the computational effort in the digital domain. Due to the fact that all three stages are scalable, we would like to propose implementation of 3 different versions of the circuits corresponding to the 3x3, 9x9 and 16x16 pixel matrix. The analog part was designed in TSMC 0.35 um process however never tapped-out, but it was tested using post layout parasitics extraction. The digital functionalities and performance were FPGA proven.

**Detailed description**
 	 	 	
**Figure 1** shows the Capacitive Transimpedance Amplifier (CTIA) which integrates the photodetector currents and outputs a voltage that represents either the pixel value or the difference between horizontally-adjacent pixels. The switches can control the orientation of the integration capacitor.

![](https://efabless-user-uploads.s3.amazonaws.com/adb4ce66-195b-4558-b5c0-209163a1e411/Fig6.png)
**Figure 1: Capacitive Transimpedance Amplifier (CTIA)**

The RLBP generator (abbreviated as RPG) is shown in **figure 2.** An input comparator compares the local gradient value for each pixel (Vpixel) to a reference voltage (Vref).  When Vpixel > Vref , the digital output of the comparator is 1, and 0 otherwise. The digital comparator outputs are sequentially stored in an array of 3 × 3 flip-flops, organized as three shift registers. The RPG outputs an 8-bit RLBP with the output of all the flip-flops except for the one at the center.

![](https://efabless-user-uploads.s3.amazonaws.com/59181f69-54ec-4e7e-929b-944afe53f73f/Fig9.png)
**Figure 2: Architecture of the RPG**

The digital coprocessor illustrated in **figure 3** to perform face recognition. It is composed of four modules, and is responsible for processing the RLPBs of each pixel using LDA projection using LDA coefficients previously calculated, and computing the face classification using euclidean distance. The digital coprocessor outputs the ID of the corresponding subject in the image

![](https://efabless-user-uploads.s3.amazonaws.com/409bc423-449d-48aa-8afb-e2aa6f996c24/Fig10.png)
**Figure 3: Architecture of the digital coprocessor**

**Figure 4** shows the linear discriminant analysis (LDA) projection module. The module transforms the 8-bit RLBP into a 6-bit uniform RLBP (uRP). For each uRP value received, the module accumulates the value of its corresponding LDA coefficient, thus performing histogram computation and LDA projection in a single step.

![](https://efabless-user-uploads.s3.amazonaws.com/407b0f75-6bbd-47e1-bf47-023bf3a71aca/Fig11.png)
**Figure 4: Architecture of the LDA projection module**

![](https://efabless-user-uploads.s3.amazonaws.com/3f34ff8c-36a2-48c2-9865-cf430e364134/Fig12.png)
**Figure 5: Euclidean distance module**

![](https://efabless-user-uploads.s3.amazonaws.com/6aa26dc2-aa2e-4a1a-88d1-804c923b4212/Fig13.png)
**Figure 6: Classification module**

![](https://efabless-user-uploads.s3.amazonaws.com/7d25f4bb-5ed2-40a7-8280-9e38a83071d5/Fig15.png)
**Figure 7: Layout of the CTIA and the integration capacitor implemented on the TMSC 0.35 µm process, the schematic can be found in [2].**

The FPGA implementation of the digital coprocessor has utilized 4345 LUT, 1298 Flip Flops and two block rams of 4 KB each, however the memory requirements relate to the image and object’s database size. The above mentioned metrics prove that the proposed core can be implemented using the resources of the user project area in the MPW program. 

**Design Goals**

* Implementation of the circuit on 130 nm technology using open source tools and Skywater 130 PDK. 
* Scale up the circuit in order to examine the scaling effects in booth: analog and digital domains, 
* Application of SRAM macros in order to instantiate the RAM memory in the user project area.

**References**

[1] Valenzuela, Wladimir, Javier E. Soto, Payman Zarkesh-Ha, and Miguel Figueroa. 2021. "Face Recognition on a Smart Image Sensor Using Local Gradients" Sensors 21, no. 9: 2901. https://doi.org/10.3390/s21092901
[2] Soto, J. E., Valenzuela, W. E., Díaz, S., Saavedra, A., Figueroa, M., Ghasemi, J., & Zarkesh-Ha, P. (2017, December). An intelligent readout integrated circuit (iROIC) with on-chip local gradient operations. In 2017 24th IEEE International Conference on Electronics, Circuits and Systems (ICECS) (pp. 360-362). IEEE. https://doi.org/10.1109/ICECS.2017.8292082

**Team Members++

Maximiliano Cerda – Team Leader – Student BSc. Eng. University of Bío-Bío, Chile
Darwin Muñoz – Team Member – Student BSc. Eng. University of Bío-Bío, Chile
Mauricio Montanares – Team Member – Student BSc. Eng. University of Bío-Bío, Chile
Norman Mendez – Team Member – Student BSc. Eng. University of Bío-Bío, Chile
Krzysztof Herman – Team Advisor – DSc. Eng. University of Bío-Bío, Chile
Wladimir Valenzuela – Team Advisor – MSc. Eng. University of Concepción, Chile
Jorge Marin -  Team Advisor, DSc. Eng. AC3E Canter, Valparaiso, Chile



