# How to Use GnuPG to Ensure Your Downloaded Seedcake APK is Genuine and Untampered

## Prerequisites
1. Make sure you have GnuPG (GPG) installed on your system. You can download it [here](https://gnupg.org/download/#binary).

## Step-by-Step Verification Guide

### **Step 1: Download Necessary Files**
- APK: `Seedcake-vX.XXXX.XX.XX-release.apk`
- Signature: `Seedcake-vX.XXXX.XX.XX.apk.asc`
- SHA256 Hash File: `SHA256SUM-vX.XXXX.XX.XX.asc`

🔗 [Seedcake Releases Page](https://github.com/F4bioo/Seedcake/releases)

### **Step 2: Import Developer's Public Key**

**Option 1**: Download from [GitHub](https://github.com/F4bioo/Seedcake/blob/master/pubkey/Fabio_Marinho_0xA601BBAF_public.asc) or [Direct Link](https://fappslab.com/seedcake/pubkey/Fabio_Marinho_0xA601BBAF_public.asc).

**Option 2**: Copy-Paste Key. Alternatively, simply copy the content below and paste it into a text editor. Save the file as `Fabio_Marinho_0xA601BBAF_public.asc.`

<details>
  <summary>[Click to view the pubKey]</summary>

  ```
-----BEGIN PGP PUBLIC KEY BLOCK-----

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
+6pXQsW2V69vnxJeGrDLQdTV
=nJXN
-----END PGP PUBLIC KEY BLOCK-----

  ```
</details>

### **Step 3: Verify SHA256 Hash**

1. Open the `SHA256SUM-vX.XXXX.XX.X.asc` file with a text editor. It will look something like this:

    ```
    -----BEGIN PGP SIGNED MESSAGE-----
    Hash: SHA256
    
    37a0546e9f819c23acfc0b51c3de6283c0dff47570fd6a4b1886382b8656bc3f    Seedcake-v1.2023.09.14-release.apk
    -----BEGIN PGP SIGNATURE-----
    
    iQGzBAEBCAAdFiEEgw3NZF3TNv6RXSCIPQphiaYBu68FAmUDBrIACgkQPQphiaYB
    u68VJQv/eXeKqKq6HdJbanXivmWW5cbHWdPY5lTqty+EjaoL3lREGlKFImRXaShO
    7sDfz+3v4+rza1aOFRendD5Qos2f2kJJDU3AgWRMyCcO+vo/h2f/5/X5e9yFHzG+
    8f1qoyJZ1zKTzYAayZWm8o03muAgjJ/XKTQqkrlEo9Dca3teLXrupwfBYhXsnAjW
    SsUoGJtpO3pvqZ6+JlduUO9iWGslfBJJGHq+ap9QErEkhcXhoUnilqJhpM6Nq6Eg
    giYq3znnvU07gZLlhJ1WelbBFdbsb/QnRWAv9+erslYFOApFGxTJeNxQAQSkZTJ3
    Q2TWuIh/1GPJgtuZSrzGcGwVvLS1EO0dUOemH7b39bEspsQAQubLk21Ti1SUBtgY
    UFih1NrnDwm+JzKngGjt57j90IWHDpqXlScpeVOAchAbdHp95aZQXcxeC+Y0uzaV
    fS9lRBW0neYJqo9gGEYKOW8vl1pmn2WFY/q2qEdZ3BGRSpSJi5L7Ts0o1XkC5nrS
    0LUubEbD
    =vxHs
    -----END PGP SIGNATURE-----
    ```
2. The actual SHA256 hash is the string of characters and numbers before the APK file name (`37a0546e9f...`). Compare this with the SHA256 hash you can generate for the APK file you downloaded. Run the command.

#### On Linux/Mac:
```bash
shasum -a 256 Seedcake-v1.2023.09.14-release.apk
```

#### On Windows:
Open the Command Prompt as an administrator and run:
```bash
CertUtil -hashfile Seedcake-v1.2023.09.14-release.apk SHA256
```

3. If the hashes match, the downloaded APK is intact.

### **Step 4: Validate SHA256 Hash File Signature**

Run the following command to verify that the `SHA256SUM-vX.XXXX.XX.X.asc` has been signed by Fabio Marinho.

#### On Linux/Mac:
```bash
gpg --verify SHA256SUM-v1.2023.09.14.asc
```

#### On Windows:
Open the Command Prompt as an administrator and run:
```bash
gpg --verify SHA256SUM-v1.2023.09.14.asc
```

If all is well, you should see a message indicating that the signature is valid and made with the key corresponding to the fingerprint `830DCD645DD336FE915D20883D0A6189A601BBAF`

or something like:
`Good signature from "Fabio Marinho <costa.fbo@gmail.com>"`

---

### **Step 5: Verify APK File Signature**

After downloading, import the pubKey into your GPG keyring and run the command.

#### On Linux/Mac:
```bash
gpg --import Fabio_Marinho_0xA601BBAF_public.asc
```

#### On Windows:
Open the Command Prompt as an administrator and run:
```bash
gpg --import Fabio_Marinho_0xA601BBAF_public.asc
```

1. Verify the Fingerprint: Confirm that the fingerprint of the imported key matches that provided by the developer:

Expected Fingerprint: `830D CD64 5DD3 36FE 915D  2088 3D0A 6189 A601 BBAF`

To check, run the command:

```bash
gpg --fingerprint costa.fbo@gmail.com
```

Make sure that the listed fingerprint matches the one provided.

2. Verify the Signature: After downloading the APK and its corresponding `.asc` file, you can verify the signature using the following command:

#### On Linux/Mac:
```bash
gpg --verify Seedcake-v1.2023.09.14-release.apk.asc Seedcake-v1.2023.09.14-release.apk
```

#### On Windows:
```bash
gpg --verify Seedcake-v1.2023.09.14-release.apk.asc Seedcake-v1.2023.09.14-release.apk
```

If all is well, you should see a message indicating that the signature is valid and made with the key corresponding to the fingerprint `830DCD645DD336FE915D20883D0A6189A601BBAF`

or something like:
`Good signature from "Fabio Marinho <costa.fbo@gmail.com>"`

---

This ensures that the APK file has indeed been provided by developer Fabio Marinho and has not been tampered with.

---

### Explaining Technical Terms

To make this guide more accessible, even for those who may not be entirely familiar with some of the technical terms, let's clarify some key concepts:

#### SHA-256

SHA-256 (Secure Hash Algorithm 256-bit) is a cryptographic hash algorithm that generates a fixed 256-bit hash value from input data. It is commonly used in security applications and for ensuring data integrity. To learn more, you can consult the [Wikipedia article on SHA-256](https://en.wikipedia.org/wiki/SHA-2).

#### GnuPG

GnuPG (GNU Privacy Guard) is encryption software that helps protect communication and files from unauthorized access. It uses a combination of asymmetric and symmetric encryption to ensure data security. For more details, you can check out the [Wikipedia article on GnuPG](https://en.wikipedia.org/wiki/GNU_Privacy_Guard).