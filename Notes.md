sudo impacket-smbserver share ~/loot -smb2support -ip <ip_address>
Parameter	                               Purpose
-smb2support	                      Enable SMB2 support (required for modern Windows)
-username / -password	              Set authentication credentials
-ip	                                Specify listening IP
-port	                              Specify port (default 445)
-readonly	                          Read-only share
