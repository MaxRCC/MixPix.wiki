**Abstract**


We propose a development of a mixed signal circuit, which processes signals from (CMOS) image sensors in both analog and digital domains in order to perform face recognition. The circuit has three cores: (1) an analog preprocessor, (2) a digital ringed local binary patterns generator (RLBP) and (3) a digital coprocessor, which classifies patterns. The principal advantage of the circuit is that it calculates the local differences between adjacent pixels using analog technique for the whole sensor array simultaneously during the image capture, which significantly reduces the computational effort in the digital domain. Due to the fact that all three stages are scalable, we would like to propose implementation of 3 different versions of the circuits corresponding to the 3x3, 9x9 and 16x16 pixel matrix. The analog part was designed in TSMC 0.35 um process however never tapped-out, but it was tested using post layout parasitics extraction. The digital functionalities and performance were FPGA proven.

**Detailed description**
 	 	 	
Figure 1 shows the Capacitive Transimpedance Amplifier (CTIA) which integrates the photodetector currents and outputs a voltage that represents either the pixel value or the difference between horizontally-adjacent pixels. The switches can control the orientation of the integration capacitor.

![](https://efabless-user-uploads.s3.amazonaws.com/adb4ce66-195b-4558-b5c0-209163a1e411/Fig6.png)


