**Abstract**


We propose a development of a mixed signal circuit, which processes signals from (CMOS) image sensors in both analog and digital domains in order to perform face recognition. The circuit has three cores: (1) an analog preprocessor, (2) a digital ringed local binary patterns generator (RLBP) and (3) a digital coprocessor, which classifies patterns. The principal advantage of the circuit is that it calculates the local differences between adjacent pixels using analog technique for the whole sensor array simultaneously during the image capture, which significantly reduces the computational effort in the digital domain. Due to the fact that all three stages are scalable, we would like to propose implementation of 3 different versions of the circuits corresponding to the 3x3, 9x9 and 16x16 pixel matrix. The analog part was designed in TSMC 0.35 um process however never tapped-out, but it was tested using post layout parasitics extraction. The digital functionalities and performance were FPGA proven.

**Detailed description**
 	 	 	
Figure 1 shows the Capacitive Transimpedance Amplifier (CTIA) which integrates the photodetector currents and outputs a voltage that represents either the pixel value or the difference between horizontally-adjacent pixels. The switches can control the orientation of the integration capacitor.

![](https://efabless-user-uploads.s3.amazonaws.com/adb4ce66-195b-4558-b5c0-209163a1e411/Fig6.png)
**Figure 1: Capacitive Transimpedance Amplifier (CTIA)**

The RLBP generator (abbreviated as RPG) is shown in **figure 2.** An input comparator compares the local gradient value for each pixel (Vpixel) to a reference voltage (Vref).  When Vpixel > Vref , the digital output of the comparator is 1, and 0 otherwise. The digital comparator outputs are sequentially stored in an array of 3 × 3 flip-flops, organized as three shift registers. The RPG outputs an 8-bit RLBP with the output of all the flip-flops except for the one at the center.

![](https://efabless-user-uploads.s3.amazonaws.com/59181f69-54ec-4e7e-929b-944afe53f73f/Fig9.png)
**Figure 2: Architecture of the RPG**

The digital coprocessor illustrated in **figure 3** to perform face recognition. It is composed of four modules, and is responsible for processing the RLPBs of each pixel using LDA projection using LDA coefficients previously calculated, and computing the face classification using euclidean distance. The digital coprocessor outputs the ID of the corresponding subject in the image

![](https://efabless-user-uploads.s3.amazonaws.com/409bc423-449d-48aa-8afb-e2aa6f996c24/Fig10.png)
**  Figure 3: Architecture of the digital coprocessor**



