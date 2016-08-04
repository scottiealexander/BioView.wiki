## Step 1: Install git

#### Windows
1. Download Git for Windows from [https://git-for-windows.github.io/](https://git-for-windows.github.io/)
2. In the install process make **sure** to mark **"Use Git from the Windows Command Prompt"** otherwise just accept all default responses.
3. Launch Matlab, type `!git` and press [Enter], if you get a bunch of text it worked!

#### Mac OSX
There are two options for OSX (I do not have access to a Mac so both are untested)

##### Via XCode
1. Open Terminal.app (search for it with spotlight or look in your applications folder)
2. Type `git` and press [Enter]. If git is installed you will see a bunch of text (in which case you're done!), otherwise you *should* be prompted to install **Xcode Command Line Tools**, which you should do. That *should* be all you need.

##### Via Git-SCM
1. Download Git from [https://git-scm.com/downloads](https://git-scm.com/downloads)
2. Follow the instructions (if you are given an option to install for command line or "terminal" or anything like that, do so)

You should verify that you installed **git** properly by launching Matlab, then type `!git` and press [Enter], if you get a bunch of text it worked!

## Step 2: Clone the BioView repository
1. Launch Matlab and navigate to the folder in which you would like to install BioView, on Mac OSX this might be `/Users/<your_name>/Documents/MATLAB/`, on Windows this might be `C:\Users\<your_name>\Documents\MATLAB\`.
2. In the Matlab command window, type `!git clone https://github.com/scottiealexander/BioView.git` and press [Enter]. This will install BioView in a folder called 'BioView' (how original...) in the folder that you are in.
3. For subsequent steps, the BioView folder that you just created will be referred to as the "BioView install folder".

## Step 3: Acquire **LOCI_TOOLS**
1. Download **LOCI_TOOLS** from the [Bio-Formats](https://downloads.openmicroscopy.org/bio-formats/5.1.10/) website, or for direct download [HERE](https://downloads.openmicroscopy.org/bio-formats/5.1.10/artifacts/loci_tools.jar).
2. Move the file **loci_tools.jar** to the BioView install folder (see Step 2). BioView will **not** work unless it can find loci_tool.jar.

## To update BioVIew
1. Launch Matlab, navigate to the new BioView install folder (see Step 2).
2. In the Matlab command window type `Update()` and press [Enter].
3. If all goes well you **should** see a message with the word "SUCCESS".
4. If the update fails, please email the developer (i.e. me).