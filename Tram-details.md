the server check all tram<br/>
all the tram is encapsulated with the SOH and EOT also an error is return to the client<br/>
if all is good the server responding normally<br/>
for the future "...." are the datas in (str); exemple (0x31 0x30 0x32 = "102") (ASCII table)<br/><br/>

* `0x01 0x06 .... 0x04` = `SOH ACK .... EOT` ; this tram is a normal responding<br/>
* `0x01 0x15 .... 0x04` = `SOH NAK .... EOT` ; this tram is an error responding<br/><br/>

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

###  Set_config
send by client:               * `0x01 0x3B 0xXX .... 0x04`; 0xXX can be 0x61 to 0x67; [value]<br/>
normal responding  of server: * `0x01 0x06 0x04` <br/>

###  Get_Config
send by client:               * `0x01 0x3C 0xXX .... 0x04`; 0xXX can be 0x61 to 0x67; [value] <br/>
normal responding  of server: * `0x01 0x06 .... 0x1F .... 0x1F .... 0x1F 0x04`;[value_x;value_x+1;value_x+2;...] <br/>

###  Capture_Eos_Dslr
send by client:               * `0x01 0x3D .... 0x04` ;[exposure] <br/>
normal responding  of server: * `0x01 0x06 0x04` <br/>

###  Download
send by client:               * `0x01 0x3E .... 0x1F .... 0x1F .... 0x1F 0x04` ;[folder_path;file_name;file_dest]<br/>
normal responding  of server: * `0x01 0x06 0x04` <br/>

###  Delete_File
send by client:               * `0x01 0x3F .... 0x04` ;[path_file_name]<br/>
normal responding  of server: * `0x01 0x06 0x04` <br/>

###  Ls_Files
send by client:               * `0x01 0x40 0x04` ;<br/>
normal responding  of server: * `0x01 0x06 .... 0x1D .... 0x1F .... 0x1F .... 0x1D .... 0x1F 0x04` ; [path_folder_x,file_x,file_x+1,path_folder_y,file_y,...] <br/>

###  Mk_Dir
send by client:               * `0x01 0x41 .... 0x04` ;[path_file_name]<br/>
normal responding  of server: * `0x01 0x06 0x04` <br/>