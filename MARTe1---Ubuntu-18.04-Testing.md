Welcome to the MARTe1 wiki!

This fork of MARTe1 is derived from Damian Karkinsky's toomanych/MARTe1 which is a fork of Andre Neto's master git copy derived from the 2011 EFDA-MARTe SVN repository hosted at IST.

Status Notes

1. 2018-06-13 branch full->fix-compilation-script on Ubuntu 18.04 (VM)

Test is whether Examples/WaterTank works (i.e. MARTe-WaterTank.sh MARTe-WaterTank.cfg runs).
No.

Issue : Cannot immediately check the errors, since with latest javac compiler on Ubuntu 18.04, the JTLogger component does not build (LoggerTree.java:134 Enumeration<TreeNode> cannot be converted to Enumeration<DefaultMutableTreeNode>.   This javac is version 10.0.1.  Solution : add to JFLAGS --release 8

Issue : Modules which failed to build
a) .cfg needs to s/MarteSupLib/MARTeSupLib
b) GAMS/WaveformGenerator2009  needs a manual linux/ directory to be created due to ExpEval dependency.
c) GAMs/PIDGAM needs a working cint or else the sinfo.cpp file is empty.

The 3rdPartyLibs version of cint needs some instructions to make it usable.