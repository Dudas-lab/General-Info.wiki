# Contents  

1. [Accessing VU HPC (MIF)](#how-to-ask-for-access-on-vu-hpc-mif)  
2. [SSH Keys](#ssh-keys)  
   - [Windows PowerShell](#windows-powershell)  
   - [Linux and macOS](#on-linux-and-macos)  
   - [PuTTYgen](#puttygen)  
3. [Add the Public Key to the Server](#step-2-add-the-public-key-to-the-server)  
   - [MIF HPC Server](#mif-hpc-server)  
   - [GitHub](#github)  
4. [Accessing Servers and Key Usage](#step-3-accessing-servers-and-key-usage)  
   - [Linux/macOS Terminal](#using-linuxmacos-terminal)  
   - [Windows PowerShell](#using-windows-powershell)  
   - [PuTTY](#using-putty)  
   - [VS Code](#using-vs-code)  
5. [Syncing with GitHub](#syncing-with-github)  
6. [Extra stuff](#extra-stuff)  

## How to ask for access on VU HPC (MIF)

Fill in the [form](https://forms.office.com/Pages/ResponsePage.aspx?id=ghrFgo1UykO8-b9LfrHQEidLsh79nRJAvOP_wV9sgmdURTNUUVhJTzFGOVFWR0Y1STZBMUFNRE4yRy4u) and pray for the best (500--1000 CPUh are free for VU members). 



# Before doing anything it is recommended to read the [MIF documentation](https://mif.vu.lt/itwiki/hpc)

### SSH Keys  
SSH keys are cryptographic key pairs used for secure, password-less authentication.  
They are commonly used on **HPC servers** to log in securely, transfer files,  
and run jobs without needing to enter a password each time.  

**Key parts:**
- **Private key**: Stays on your local machine and should never be shared.  
- **Public key**: Shared with servers to verify your identity.  
- **Key pair**: The combination of private + public keys used for authentication.

### Setting up SSH Keys

#### Step 1: Generate SSH Key using:

### Terminal
#### Windows powershell:

**NOTE: when running terminals for ssh creation and modification it is best to do so on admin privileges**
Windows 10+ has OpenSSH built in. Run:
```
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```
Keys are saved to: C:\Users\<YourUser>\.ssh\id_rsa

To show your public key:

```
type $env:USERPROFILE\.ssh\id_rsa.pub
```

#### On Linux and macOS
Open the terminal and run:
```
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```
Press Enter to accept the default file location (~/.ssh/id_rsa).
Enter a passphrase (optional, but more secure).

This will generate:

~/.ssh/id_rsa (private key)

~/.ssh/id_rsa.pub (public key)

To view your public key (to copy into HPC or GitHub):
```
cat ~/.ssh/id_rsa.pub
```


#### PuTTYgen 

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

## Step 3: Accessing Servers and key usage.
### Connecting to the MIF HPC
#### Using Linux/macOS Terminal
```
ssh username@hpc.mif.vu.lt
```
If your key is not the default one (~/.ssh/id_rsa):

```
ssh -i ~/.ssh/my_custom_key username@hpc.mif.vu.lt
```
#### Using Windows PowerShell
```
ssh username@hpc.mif.vu.lt
```
If using a custom key:

```
ssh -i C:\Users\<User>\.ssh\my_custom_key username@hpc.mif.vu.lt
```
#### Using PuTTY
- Open PuTTY.
- In Host Name, enter: username@hpc.mif.vu.lt
- Go to Connection > SSH > Auth → browse and load your private key (.ppk).
- Click Open to connect.

#### Using VS code
- Install the **Remote - SSH** extension.
- Press F1 and select Remote-SSH: Connect to Host. (CTRL + SHIFT + p is the shortcut to open Remote options)
- Add:
```
Host VUHPC
    HostName hpc.mif.vu.lt
    User username
    IdentityFile ~/.ssh/id_rsa
```
to your ~/.ssh/config file (or on Windows: C:\Users\<User>\.ssh\config).
- Connect directly from VS Code.

## Syncing with github 

Run:

```
ssh -T git@github.com

```
The first time, type "yes" to trust the host.
You should see:
Hi <username>! You've successfully authenticated...

### Extra stuff
- Test your SSH key agent (useful if you have multiple keys):
```
ssh-add -l
```

If empty, add your key with:
```
ssh-add ~/.ssh/id_rsa
```

- Copying files to/from HPC:
```
scp file.txt username@hpc.mif.vu.lt:/path/to/dir
scp username@hpc.mif.vu.lt:/path/to/file.txt .
```

- Persistent config: Keep your connection settings in ~/.ssh/config for simplicity.
# Dev notes: 
If there is more stuff that needs to be added you can create an issue and just assign it to ChlorIdas
If there are problems that someone ran into while setting up, please create an issue as well so that we can start creating a FAQ