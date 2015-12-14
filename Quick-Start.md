### 1. Cloning repository 

get a copy of the project files by simply executing the following command in the terminal

    git clone https://github.com/leardilap/DCC_Adaptable.git

### 2. Loading the FPGA Configuration file

open the Quartus Software and then open the de2i_150_qsys_pcie.qpf project file

    File -> Open Project -> de2i_150_qsys_pcie.qpf

open the Programmer and programm the device with the de2i_150_qsys_pcie.sof file following the [terasic documentation](http://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=163&No=529&PartNo=5)

    Tools -> Programmer -> Add File -> Using JTAG mode -> Start Configuration

after configuring the FPGA we need to restart the processor by typing in the terminal 

    reboot

### 3. Configuring the Host Application

Copy the Demonstrations/PCIe_SW_KIT/ folder from the Support CD into the Atom system

go to the folder containing the executable

    cd /home/root/PCIe_SW_KIT/linux/PCIe_DriverInstall/yocto-3.0.32

run the driver installation proper to your yocto version

    ./load_terasic_qsys_pcie_driver.sh

### 4. Executing the Application

copy the folder linux_app to the Atom system, compile and execute

    cd linux_app/
    make
    ./dcc