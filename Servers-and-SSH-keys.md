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
<img width="795" height="567" alt="lab wiki" src="https://github.com/user-attachments/assets/375c4557-be26-4bf9-a6ab-df4e5d0f06d5" />


#### Step 2: Add the Public Key to the Server
## MIF HPC SERVER
To add a key to your HPC profile you have to go to their [Waldur website](https://hpc.mif.vu.lt/login/) (Note: you have to sign in via **eduGAIN** or **LITNET FEDI**
After signing in go to SSH Keys and paste the public key.
<img width="1919" height="963" alt="hpc" src="https://github.com/user-attachments/assets/ef4e7991-4ed1-4bc6-9f8a-6e240a86245c" />

## Github
The procedure for adding SSH keys to github is the same as on the HPC website
- Go to settings
- Go to SSH keys
- Paste public key
<img width="1917" height="967" alt="github_key" src="https://github.com/user-attachments/assets/8dddb1be-3dce-4592-bb7f-cd60ef38d1f5" />

### Step 3: Accessing Servers and key usage.
## Using Putty 


