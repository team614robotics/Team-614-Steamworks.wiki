# Before installing packages!
Open a terminal. Enter each of the following lines:
```bash
sudo apt update
sudo apt upgrade
reboot
```

If prompted, input a `y` to continue with operation

Be in the habit of doing this prior to any package installation unless you have entered these commands extremely recently.
# Installing a Java Development Kit (JDK)
Open a terminal. Enter the following:
```bash
sudo apt install java-common
```
If prompted, input a `y` to allow installation.

# Installing Eclipse
Open a terminal. Enter the following:
```bash
sudo apt install eclipse
```

# Getting code onto your development environment
If you have some directory you would like to use, open a terminal and navigate to it.

If you'd like to create one, open a terminal and input the following:
```bash
cd ~
mkdir Robotics
cd Robotics
git clone https://github.com/team614robotics/Team-614-Steamworks.git
```

