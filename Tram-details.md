the server check all tram<br/>
all the tram is encapsulated with the SOH and EOT also an error is return to the client<br/>
if all is good the server responding normally<br/>
for the future "...." are the datas in (str); exemple (0x31 0x30 0x32 = "102") (ASCII table)<br/><br/>

* `0x01 0x06 .... 0x04` = `SOH ACK .... EOT` ; this tram is a normal responding<br/>
* `0x01 0x06 .... 0x04` = `SOH NAK .... EOT` ; this tram is a error responding<br/><br/>

this is the list of the tram and the structure of data <br/><br/>

###  Version
send by client :              * `0x01 0x05 0x04` <br/>
normal responding  of server: * `0x01 0x06 .... 0x04` ;[release_version]<br/>

###  Close server
send by client:               * `0x01 0x00 0x04` <br/>
normal responding  of server: * `no responding` <br/>

###  Check_Apn
send by client:               * `0x01 0x3A 0x04` <br/>
normal responding  of server: * `0x01 0x06 0x04` <br/>

###  Capture_Eos_Dslr
send by client:               * `0x01 0x3D .... 0x04` ;[exposure] <br/>
normal responding  of server: * `0x01 0x06 0x04` <br/>

###  Download
send by client:               * `0x01 0x3E .... 0x1F .... 0x1F .... 0x1F 0x04` ;[file_path;file_name;file_dest]<br/>
normal responding  of server: * `0x01 0x06 0x04` <br/>
