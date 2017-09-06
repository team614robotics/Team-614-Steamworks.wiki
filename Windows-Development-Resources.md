# Determining Windows Version
Prior to setting up your development environment, you should first figure out if you are running a 32-bit or 64-bit version of Windows.

To do so, open a command prompt (**WIN + R**).

Enter the following:
`wmic os get osarchitecture`

The output should display something along the lines of:
`OSArchitecture
64-bit`

# Downloading the Java Development Kit (JDK)
## 32-Bit
Go to http://www.oracle.com/technetwork/java/javase/downloads/index.html. The newest Java Platform (JDK) should have a Download button near the top of the page.

Click the Download button, read and accept the Oracle Binary Code License Agreement for Java SE conditions, and download the Windows x86 (32-bit CPU instructions) executable.

## 64-Bit
Go to http://www.oracle.com/technetwork/java/javase/downloads/index.html. The newest Java Platform (JDK) should have a Download button near the top of the page.

Click the Download button, read and accept the Oracle Binary Code License Agreement for Java SE conditions, and download the Windows x64 (64-bit CPU instructions) executable.

# Downloading Eclipse IDE
Refer to https://wpilib.screenstepslive.com/s/4485/m/13503/l/599679-installing-eclipse-c-java

# Downloading GitHub Desktop (optional, Eclipse has git support available in client)
Download the client from https://desktop.github.com/

This is only useful if you would prefer to work outside of an IDE (more power to you!)