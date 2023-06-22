## VPE Model Definition

The VPE model is a Go language struct, defined as follows:

```golang
type NetVpe struct {
	ID         int64     `json:"id,string" form:"id"`            // Primary ID
	NodeId     int64     `json:"node_id,string" form:"node_id"`  // Node ID
	LdapId     int64     `json:"ldap_id,string" form:"ldap_id"`  // LDAP ID
	Name       string    `json:"name" form:"name"`               // Device name
	Identifier string    `json:"identifier" form:"identifier"`   // Device Identifier - RADIUS
	Hostname   string    `json:"hostname" form:"hostname"`       // Device host address
	Ipaddr     string    `json:"ipaddr" form:"ipaddr"`           // Device IP
	Secret     string    `json:"secret" form:"secret"`           // Device RADIUS Secret
	CoaPort    int       `json:"coa_port" form:"coa_port"`       // Device RADIUS COA port
	Model      string    `json:"model" form:"model"`             // Device model
	VendorCode string    `json:"vendor_code" form:"vendor_code"` // Device vendor code
	Status     string    `json:"status" form:"status"`           // Device status
	Tags       string    `json:"tags" form:"tags"`               // Tags
	Remark     string    `json:"remark" form:"remark"`           // Remark
	CreatedAt  time.Time `json:"created_at"`                     // Created at
	UpdatedAt  time.Time `json:"updated_at"`                     // Updated at
}

```


## Field explanations:

* ID: Unique identifier of the VPE device
* NodeId: Node ID
* LdapId: LDAP ID
* Name: Name of the VPE device
* Identifier: RADIUS identifier of the device
* Hostname: Host address of the device
* Ipaddr: IP address of the device
* Secret: RADIUS Secret of the device
* CoaPort: RADIUS COA port of the device
* Model: Model of the device
* VendorCode: Vendor code of the device
* Status: Status of the device
* Tags: Tags of the device
* Remark: Remarks about the device
* CreatedAt: When the device entry was created
* UpdatedAt: When the device entry was last updated


## VPE Creation

The creation of a VPE device primarily involves:

* Submit a form containing device information
* Validate necessary fields are not empty (e.g., name, VendorCode, and Identifier)
* Create the new VPE device in the database

<img width="1262" alt="image" src="https://github.com/talkincode/toughradius/assets/377938/e37804e4-e047-481e-a3b6-12d8f4d4c092">

