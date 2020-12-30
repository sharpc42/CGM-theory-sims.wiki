Let's go over how to set up both our code and the accompanying Athena++ framework.

# Download and Setup

Athena++ is required to run the CGM Virtual Environment. To get Athena++, you’ll need to head over to the download page and follow its [instructions](https://princetonuniversity.github.io/athena/download.html). If you’re familiar with Git and repositories, then you’ll be right at home.

Now that you have that, you’ll want to download the CGM Virtual Environment itself. Head over to our download page and follow its instructions. ([Insert page here once it’s up.]) Again, if you know Git, you’ll be right at home.

# OS-specific Instructions

# What's Involved

# PC vs Supercomputer

Running Athena++ and the CGM Virtual Environment is a little different on a home computer versus a supercomputer, for instance on the UW Seattle supercomputer Hyak. Therefore, these instructions will cover setup for both for completeness.

For sake of specificity, we will here cover supercomputer setup on Hyak. If you’re using a different supercomputer, unfortunately since we can’t know what it is or what it requires the instructions will likely be at least somewhat different. In that case, consult its documentation for how code such as Athena++ or our output processing software would run on it.

That said, there are some significant parallels (including parallel computing) which will be covered here, so not all hope is lost.
The way they were written, make sure to pick whichever your setup is, and then read through those instructions to the end, then from there to output file processing. We did it this way because the Hyak setup in particular runs off on its own worldline. Just roping each approach off seemed to be the most straightforward way of handling this documentation.

## General Stuff

You’ve downloaded both the CGM Virtual Environment and Athena++ to your platform, and due to the wonders of Git have already implicitly set them up. Now, you’ll need to take the following steps.

* Copy and paste the file “athinput.cgm” from your CGM Virtual Environment download directory into the “bin” folder of where you installed Athena++ (which should have the parent folder “athena-public-version.”)

* Similarly copy and paste the file “cgm.cpp” from your CGM Virtual Environment download directory into the “pgen” folder under the “src” folder of where you installed Athena++

* For output file processing, you’ll simply need to decide where in your file system you want it to take place, for organization’s sake, then copy and paste the [relevant Python files] to that location. Whenever you run a simulation, you’ll want to copy and paste the output files, of the type you specify in the parameter input text file (typically either “.vtk” or “.athdf”), from the “bin” folder in your Athena++ directory to that file location which you’ve designated for processing.

**Command Line Quick Tutorial**

This section is intended for those without exposure to or experience with *NIX system command line as you’d find in a Linux or Mac OS, for example. If you are at least in the ballpark of an expert here, you can probably skip this without fear of future pitfalls.

## Running From a PC

This is the simple part. If you’re running the CGM Virtual Environment and Athena++ from your home computer, then chances are you’re running in serial: for instance, perhaps you are perfecting some modifications or trial setups in a quick, iterative fashion. This form of computation means setup is straightforward. Let’s begin.

Once you’ve gotten the relevant files in their respective folders as was previously detailed, you just need to hop into your OS command line and start inputting.

First, Athena++ needs to be configured correctly. Make sure you’re in the “athena-public-version” parent folder. Then, type in the following: which for a serial setup is the generic, always-needed command sans magnetic fields:

    ./configure.py --prob cgm

This tells Athena++ that you are running the “cgm.cpp” problem file we’ve provided.

Next, type in “make clean” then “make”. This erases previous versions of key files, in particular the main “athena” file, and then builds new ones from the specified problem files with the passed keys, of which in this baseline command we have passed none.

**Magnetic Fields**: The main key you would want to pass is the one to enable magnetic fields. Just type in an extra “-b” to the above command if you want to do that. Otherwise the simulation will proceed once started in a purely hydrodynamic environment instead of a magnetohydrodynamic one.

(You can pass other keys which affect various things to include parallel computation, which we cover in the companion section. If you’re interested, you can find the whole list of possibilities [here](https://github.com/PrincetonUniversity/athena-public-version/wiki/Configuring).)

After you type in “make” and the ensuing process completes without error — if it doesn’t, please let us know what happens in detail, including any and all nightmarish command line error output, via the provided information under “Contact” — change directories to the “bin” folder. 

Now you’re ready to run a simulation!

To do that, once in the “bin” folder, type

    ./athena -i athinput.cgm

This tells Athena++ to execute using the parameter input text file we’ve provided. To understand how to setup different CGM scenarios, check out the parameter input file section coming up here in a bit.

Once the simulation is completed, copy and paste the output files to your own designated output processing folder for visualization and analysis using our rendering and plotting code. We’ll cover this in detail under “Output File Processing.”

## Running From Hyak

This is fairly more complicated. While you can run serial on a single node on a supercomputer (in which case, see the previous instructions), the whole fun of it is to run in parallel with multiple nodes according to your system provider. This is typically for the really ridiculous setups of super high resolutions and detailed meshes, that kind of thing. Let’s begin.

### Hyak-specific Instructions

This is a quick overview of the information available at the [official Hyak wiki](https://wiki.cac.washington.edu/display/hyakusers/WIKI+for+Hyak+users). Always default to what’s in here if there are any conflicts or questions or otherwise weirdness between it and our summary here. We’re just trying to cover the quick and dirty details particular to using the CGM Virtual Environment.

[Login instructions and such]

### General Instructions

Once you’ve gotten the relevant files in their respective folders, unlike with serial processing you have a bit more preliminary legwork to do. Outputs for parallel computations are best handled for us with the “hdf5” format. See the “Output File Processing” for install instructions. [where there will be install instructions for this including what the below-mentioned “your hdf5 location” would be referring to.]

First, Athena++ needs to be configured correctly. Make sure you’re in the “athena-public-version” parent folder. Then, type in the following, which is your baseline parallel command sans magnetic fields:

    ./configure.py --prob cgm -mpi -hdf5 --hdf5_path [your hdf5 location] --cxx icc

This tells Athena++ several things: first, that you are running the “cgm.cpp” problem file we’ve provided; second, that you are running in parallel on multiple nodes (the number of which you already specified) with MPI; third, that you are using “hdf5” for output files (though they specifically come out of Athena++ as “.athdf”); fourth, that you are using ICC for the C++ compiler.

Next, type in “make clean” and then “make.” This erases previous versions of key files, in particular the main “athena” file, and then builds new ones from the specified problem files with the extra keys such as “-mpi” which we’ve passed above.

**Magnetic Fields**: The main key you would want to pass is the one to enable magnetic fields. Just type in an extra “-b” to your above command if you want to do that. Otherwise the simulation will proceed once started in a purely hydrodynamic environment instead of a magnetohydrodynamic one.

(You can pass other keys which affect various things. You can find the whole list of possibilities [here](https://github.com/PrincetonUniversity/athena-public-version/wiki/Configuring).)

After you type in “make” and the ensuing process completes without error — if it doesn’t, please let us know what happens in detail, including any and all nightmarish command line error output, via the provided information under “Contact” — change directories to the “bin” folder. Now you’re ready to run a simulation!

To do that, once in the “bin” folder, type

    ./athena -i athinput.cgm

This tells Athena++ to execute using the parameter input text file we’ve provided. To understand how to setup different CGM scenarios, check out the parameter input file section coming up here in a bit.

Once the simulation is completed, copy and paste the output files to your own designated output processing folder for visualization and analysis using our rendering and plotting code. We’ll cover this in detail under “Output File Processing.”

# The Parameter Input File

# Output File Processing

There are two baseline file formats (with corresponding types) which we use in the CGM Virtual Environment depending on exact need and context: VTK and HDF5. We will cover both here in turn.

## VTK

One of the two baseline files that we use is the “.vtk” type. It is often the easier to use, as effectively no setup is required in serial — but as a consequence it is less robust, and in parallel the setup difficult increases exponentially. Therefore, it is potentially quite useful on a home PC in particular, as well as in some trial setups on a supercomputer like Hyak using single nodes, but if you want to do any kind of scaled parallel processing for larger simulations it can be very limited and so is not recommended. Opt for HDF5 in that case.

### Serial Processing

### Parallel Processing

If you insist on using VTK with parallel anyway, that’s technically fine, but with conditions. Basically, as parallel processing breaks the mesh up into different segments, you’ll have as outputs little VTK files for each segment at each output time step. Therefore, you’ll need to use Athena++’s join-file Python code to literally patch them together into a single VTK for processing at each output time step, though the performance isn’t great. The practical limit for this approach is 1000 files. If your simulation runs for more output time steps than that, you start running into errors and you’ll likely lose out on renderings and analysis for any output time steps beyond 1000. That’s simply where the code is at this time.

[Instructions for join-VTK use]

### Rendering and Plotting with the CGM Virtual Environment

By design, rendering and plotting is handled [nearly?] identically as with the HDF5 case.

## HDF5

The other of the two baseline file types we use is the HDF5 file format. It is much more robust for processing parallel computational outputs, therefore is very friendly for large simulations on supercomputers like Hyak. The fairly major catch is that there is extensive setup, which we will cover in full, and so the difficulty increases quite a bit. However, it is still easier to use alongside parallel computations than VTK, so in those contexts the difficulty is very much worth it.

Right off the bat, the weirdness starts with the fact that there are multiple file types. While HDF5 is the format, the base file type is actually “.athdf” and its companion is “.xdf.” Athena++ will output both under otherwise similar file names anytime it runs while configured for HDF5. Most if not all of the Python-based processing of HDF5 files in this project will just use the “.athdf” files, but external rendering programs that you may wish to use such as VisIt or yt will use the “.xdf” files.

The HDF5 format means that, once setup and the simulation using it completes, both serial and parallel processing work the same. You simply take the output files and feed them into your rendering and/or plotting program of choice. If that is our supplied code, see below for detailed instructions.

### Serial Processing

### Parallel Processing

### Rendering and Plotting with the CGM Virtual Environment

By design, rendering and plotting is handled [nearly?] identically as with the VTK case.