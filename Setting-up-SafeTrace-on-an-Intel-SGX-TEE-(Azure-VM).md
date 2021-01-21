# 1. Useful Links and Notes

- This is a list of hardware which supports Intel SGX - Software Guard Extensions [https://github.com/ayeks/SGX-hardware](https://github.com/ayeks/SGX-hardware). The list includes laptops, motherboards and cloud vendors
- [https://github.com/enigmampc/SafeTrace](https://github.com/enigmampc/SafeTrace)
- Enclave for COVID-19 Self Reporting from Enigma SafeTrace [https://github.com/enigmampc/SafeTrace/tree/master/enclave](https://github.com/enigmampc/SafeTrace/tree/master/enclave)
- SafeTrace Demo Video [https://www.youtube.com/watch?v=cyOuAMCQRlw&feature=youtu.be](https://www.youtube.com/watch?v=cyOuAMCQRlw&feature=youtu.be)
- [https://azuremarketplace.microsoft.com/en-us/marketplace/apps/microsoft-azure-compute.confidentialcompute?tab=Overview](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/microsoft-azure-compute.confidentialcompute?tab=Overview)
- Can run on Azure or IBM Cloud
- [https://www.codeproject.com/Articles/682948/Remote-desktop-connection-to-Ubuntu-VM-in-the-Azur](https://www.codeproject.com/Articles/682948/Remote-desktop-connection-to-Ubuntu-VM-in-the-Azur)
- Rust SGX SDK provides the ability to write Intel SGX applications in Rust Programming Language i.e. Secure SGX Enclave Development [https://github.com/apache/incubator-teaclave-sgx-sdk](https://github.com/apache/incubator-teaclave-sgx-sdk). 
- The general workflow involves a client (e.g. a Node.js client) that submits requests to an SGX enclave via a JSON-RPC server, enclave performs secure computation (or stores encrypted data) and returns a response via the JSON-RPC server to the client. 
![Safe trace CLI demo from https://www.youtube.com/watch?v=cyOuAMCQRlw&feature=youtu.be](https://github.com/jajukajulz/getting-started-guides/blob/main/img/safe-trace.png)

The private key for the TEE's enclave is unknown to all entities and often, the responses from the enclave include the TEE's public key.

- Useful SGX Blog - http://www.sgx101.com/portfolio/enclave_lifecycle/
![Illustration of a Trusted Execution Environment from http://www.sgx101.com/portfolio/enclave_lifecycle/](https://github.com/jajukajulz/getting-started-guides/blob/main/img/enclave-development-part-7-fig-1.png)

- Intel® Software Guard Extensions (Intel® SGX) Web-Based Training
https://software.intel.com/content/www/us/en/develop/articles/intel-sgx-web-based-training.html

# 2. Setting Up TEE on Azure
Setting Up VM - follow https://github.com/jajukajulz/getting-started-guides/wiki/Setting-Up-an-Azure-VM-(with-TEE-Capability)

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
 
### Other - Expected Errors

**SSH into Azure VM**

- Could not resolve hostname USERNAME:IP Address: nodename nor servname provided, or not known
    - After entering SSH command on MacOs terminal - Could not resolve hostname USERNAME:IP Address: nodename nor servname provided, or not known.
    - Possible solution is to update DNS configuration instead of using your ISP's default e.g. [https://developers.google.com/speed/public-dns/docs/using](https://developers.google.com/speed/public-dns/docs/using)

The Google Public DNS IP addresses (IPv4) are as follows:

- 8.8.8.8
- 8.8.4.4

The Google Public DNS IPv6 addresses are as follows:

- 2001:4860:4860::8888
- 2001:4860:4860::8844

**Errors during compile of safetrace app i.e.** `../safetrace$ make`

Some of the errors that can happen during compile of application i.e. after `/safetrace/make RUST_BACKTRACE=1`

- **error:** failed to run custom build command for `zmq-sys v0.11.0`

    Caused by:

    process didn't exit successfully: `/home/<username>/work/git/covid-self-reporting/enclave/safetrace/app/target/release/build/zmq-sys-51b185798a983857/build-script-main` (exit code: 101)

    -- stderr

    thread 'main' panicked at 'Unable to locate libzmq:

    "pkg-config" "--libs" "--cflags" "libzmq" "libzmq >= 4.1"` did not exit successfully: exit code: 1

    -- stderr

    - Solution:

        ```jsx
        $sudo apt-get update -y
        $sudo apt-get install -y libzmq5
        sudo apt-get install libzmq3-dev
        ```