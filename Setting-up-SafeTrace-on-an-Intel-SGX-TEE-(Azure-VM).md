# 1. Useful Links and Notes

- This is a list of hardware which supports Intel SGX - Software Guard Extensions [https://github.com/ayeks/SGX-hardware](https://github.com/ayeks/SGX-hardware). The list includes laptops, motherboards and cloud vendors
- [https://github.com/enigmampc/SafeTrace](https://github.com/enigmampc/SafeTrace)
- Enclave for COVID-19 Self Reporting from Enigma SafeTrace [https://github.com/enigmampc/SafeTrace/tree/master/enclave](https://github.com/enigmampc/SafeTrace/tree/master/enclave)
- SafeTrace Demo Video [https://www.youtube.com/watch?v=cyOuAMCQRlw&feature=youtu.be](https://www.youtube.com/watch?v=cyOuAMCQRlw&feature=youtu.be)
- [https://azuremarketplace.microsoft.com/en-us/marketplace/apps/microsoft-azure-compute.confidentialcompute?tab=Overview](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/microsoft-azure-compute.confidentialcompute?tab=Overview)
- Can run on Azure or IBM Cloud
- [https://www.codeproject.com/Articles/682948/Remote-desktop-connection-to-Ubuntu-VM-in-the-Azur](https://www.codeproject.com/Articles/682948/Remote-desktop-connection-to-Ubuntu-VM-in-the-Azur)

# 2. Setting Up TEE on Azure
Setting Up VM

### **Install the SGX driver and SDK**

- Install RUST:

    ```jsx
    $curl --proto '=https' --tlsv1.2 -sSf [https://sh.rustup.rs](https://sh.rustup.rs/) | sh
    ```

- Restart terminal to make sure updates to PATH variable have succeeded.
- Run command below to check if rust installed:

    ```jsx
    $rustc --version
    ```

    - Once Rust is installed, install the `nightly` toolchain:

        ```jsx
        $rustup toolchain install nightly
        ```

        - Install gcc:

            ```
            $sudo apt update
            $sudo apt install build-essential

            ```

        - Install `cbindgen`.cbindgen creates C/C++11 headers for Rust libraries which expose a public C API.

            ```jsx
            $cargo install bindgen
            ```

- Install SGX using `[enclave.sh](http://enclave.sh)` script from [https://github.com/jajukajulz/EnigmaSafeTraceSGXTEESetup](https://github.com/jajukajulz/EnigmaSafeTraceSGXTEESetup)

    ```jsx
    $chmod +x [enclave.sh](http://enclave.sh/)
    $./enclave.sh
    ```

- Test SGX as per instructions in [https://github.com/jajukajulz/EnigmaSafeTraceSGXTEESetup](https://github.com/jajukajulz/EnigmaSafeTraceSGXTEESetup). Be sure to clone the RUST repo in your $Home/sgx folder i.e. `$cd / $HOME`  followed by `$git clone ...`
- Other - To uninstall RUST:

    ```jsx
    $rustup self uninstall
    ```

### Make and Run SafeTrace App

[https://github.com/enigmampc/SafeTrace/tree/master/enclave](https://github.com/enigmampc/SafeTrace/tree/master/enclave)

- Clone SafeTrace repo to /work/git folder

    ```jsx
    $mkdir /work/git && cd work/git/
    $git clone SafeTrace
    ```

- Move into the `enclave/safetrace` subfolder:

    ```jsx
    $cd enclave/safetrace
    ```

- Compile the code. You should see a `Succeed` message:

    ```jsx
    $make
    ```



- Run the enclave code. You should see a message that says `Init Enclave Successfully. Binded to socket...`:

    ```jsx
    $cd bin
    $./safetrace-app
    ```
 