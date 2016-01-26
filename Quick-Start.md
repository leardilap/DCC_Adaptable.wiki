### 1. Clone Git repository 

get a copy of the project files by simply cloning the git repository on your local machine, for example by executing the following command in the terminal

    git clone https://github.com/leardilap/DCC_Adaptable.git

### 2. Load the FPGA Configuration file

open the Quartus Software and then open the de2i_150_qsys_pcie.qpf project file

    File -> Open Project -> de2i_150_qsys_pcie.qpf

open the Programmer and program the device with the de2i_150_qsys_pcie.sof file following the [terasic documentation](http://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=163&No=529&PartNo=5)

    Tools -> Programmer -> Add File -> Using JTAG mode -> Start Configuration

after configuring the FPGA we need to restart the processor by typing in the terminal of the Atom processor, for this you need to have a screen, mouse and keyboard attached to the processor side of the development board, or do ssh login using a network cable

    reboot

### 3. Configuring the Host Application

Copy the Demonstrations/PCIe_SW_KIT/ folder from the Support CD into the Atom system

go to the folder containing the executable

    cd /home/root/PCIe_SW_KIT/linux/PCIe_DriverInstall/yocto-3.0.32

run the driver installation proper to your yocto version (uname -r)

    ./load_terasic_qsys_pcie_driver.sh

### 4. Executing the Application

copy the folder linux_app to the Atom system, compile and execute

    cd linux_app/
    make
    ./dcc

you will be seeing a menu like this

    ==============================
    [0]: Led control
    [1]: Button Status Read
    [2]: MICFILTER_CNTL
    [3]: MICFILTER_RST
    [4]: MICFILTER_ADJUST
    [5]: OUTPUT1_SEL
    [6]: MENU_OUTPUT2_SEL
    [7]: MENU_BYPASS_SEL
    [8]: MENU_SUB_FACTOR
    [9]: MENU_DELAY_LENGHT
    [10]: MENU_DOWNSAMPLE_MULT
    [11]: MENU_ADAPT_WEIGHT
    [12]: MENU_ADAPT_POS_TH
    [13]: MENU_ADAPT_NEG_TH
    [14]: WRITE COEFF
    [15]: READ COEFF
    [99]: Quit
    Please input your selection:
 