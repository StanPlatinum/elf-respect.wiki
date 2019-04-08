Welcome to the dyninst_in_enclave wiki!

Goal(s):

Protecting data during it being processed by a code provider (maybe malicious) who does not want disclose the details of the code.

Threat Model:

The client (data provider) uploads his/her sensitive data onto a Server (code provider) for data processing tasks.

1. We assume that the data and the code are both encrypted and intact before the enclave starts to run the data-processing application.

2. We believe in Intel SGX, which could be seen as a trusted third party.

3. The data provider is relatively benign and won't do something to jeopardize the data privacy, e.g., sending some malicious input (triggering some unexpected attack behavior) into the code.