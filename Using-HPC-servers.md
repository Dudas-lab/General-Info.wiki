This page is dedicated to working with HPC servers
## How to ask for access on VU HPC (MIF)

Fill in the [form](https://forms.office.com/Pages/ResponsePage.aspx?id=ghrFgo1UykO8-b9LfrHQEidLsh79nRJAvOP_wV9sgmdURTNUUVhJTzFGOVFWR0Y1STZBMUFNRE4yRy4u) and pray for the best (500--1000 CPUh are free for VU members). 





### Setting up SSH keys
### Basics of working on a server

Things to add:
- SSH key cretion (via putty)
- SSH key format changing
- uplaoding keys to server
- Connecting to server and setting up via:
  - PuTTy
  - terminal
    - linux
    - windows
    - Mac
  - VSCode

#Before doing anything it is recommended to read the [MIF documentation](https://mif.vu.lt/itwiki/hpc)

### SSH Keys  
SSH keys are cryptographic key pairs used for secure, password-less authentication.  
They are commonly used on **HPC servers** to log in securely, transfer files,  
and run jobs without needing to enter a password each time.  

**Key parts:**
- **Private key**: Stays on your local machine and should never be shared.  
- **Public key**: Shared with servers to verify your identity.  
- **Key pair**: The combination of private + public keys used for authentication.

### Setting up SSH Keys for HPC Access

#### Step 1: Generate SSH Key using PuTTYgen 
PuTTYgen is a tool for creating SSH key pairs.
- Open [PuTTYgen](https://puttygen.com/#gsc.tab=0) and select the key type (usually **RSA**).  
- Click **Generate** and move your mouse around to create randomness.  
- Once generated, you will have:
  - **Public key**: copy this to add to the server later.
  - **Private key**: save this securely on your computer (you’ll use it to connect).  
- Optionally, set a **passphrase** for extra security.

#### Step 2: Add the Public Key to the HPC Server