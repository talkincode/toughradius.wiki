
<img width="661" alt="image" src="https://github.com/talkincode/toughradius/assets/377938/493c241d-6d6c-4162-9e19-64d2585c296f">


```
[2024-01-30T03:07:07+08:00]	INFO	toughradius/radius_auth.go:53	RADIUS Request: 127.0.0.1:63548 => [::]:1812
	Identifier: 229
	Code: Access-Request
	Authenticator: [226 98 134 140 196 193 206 40 234 194 132 113 204 80 115 60]
	Attributes:
		UserName: test01
		NASIdentifier: tradtest
		NASIPAddress: 10.10.10.1
		NASPort: 0
		NASPortID: slot=2;subslot=2;port=22;vlanid=100;
		NASPortType: 32
		CallingStationID: 11:11:11:11:11:11
		CalledStationID: 11:11:11:11:11:11
		EAPMessage: EAPMessage{Code=2, Identifier=0, Length=11, Type=1, Data=746573743031}
		MessageAuthenticator: 9cbd1cbf26d84153f947d776688d0acb

[2024-01-30T03:07:07+08:00]	INFO	toughradius/radius_eap_mschapv2.go:317	RADIUS Response: => 127.0.0.1:63548
	Identifier: 229
	Code: Access-Challenge
	Authenticator: [226 98 134 140 196 193 206 40 234 194 132 113 204 80 115 60]
	Attributes:
		State: 65b7f75b-7977-7235-afb6-3f81-6938add4
		EAPMessage: EAPMessage{Code=1, Identifier=229, Length=36, Type=26, Data=01e500201015df015a526074d17782ab53f462edda746f756768726164697573}
		MessageAuthenticator: 5d3554606448e04aa2afdd8ac6e958ca

[2024-01-30T03:07:07+08:00]	INFO	toughradius/radius_auth.go:53	RADIUS Request: 127.0.0.1:63548 => [::]:1812
	Identifier: 230
	Code: Access-Request
	Authenticator: [226 98 134 140 196 193 206 40 234 194 132 113 204 80 115 60]
	Attributes:
		UserName: test01
		NASIdentifier: tradtest
		NASIPAddress: 10.10.10.1
		NASPort: 0
		NASPortID: slot=2;subslot=2;port=22;vlanid=100;
		NASPortType: 32
		CallingStationID: 11:11:11:11:11:11
		CalledStationID: 11:11:11:11:11:11
		State: 65b7f75b-7977-7235-afb6-3f81-6938add4
		EAPMessage: EAPMessage{Code=2, Identifier=229, Length=65, Type=26, Data=02e5003c319f666209238de86762c2e7ed6405d2560000000000000000a0b07f8010953e9082d478ea5da8ca1d509e8cd5ccd41f7c00746573743031}
		MessageAuthenticator: e9cb02bf81c1925a166289cfc0c204da

[2024-01-30T03:07:07+08:00]	DEBUG	toughradius/radius_auth.go:304	RADIUS Response: => 127.0.0.1:63548
	Identifier: 230
	Code: Access-Accept
	Authenticator: [226 98 134 140 196 193 206 40 234 194 132 113 204 80 115 60]
	Attributes:
		VendorSpecific(311:26): e5533d41303737454130433033363345463346454242334246373043353130393431374533353435373736
		VendorSpecific(311:17): ea1c146ab9ec1e349d6e275ccc9ad1487e3650cb5460e216d68cbcc9464fb04a326d
		VendorSpecific(311:16): d245c77fa8cb8724564579ee4a149cf709f54a90464034edcd07bce4af13f36b0bf5
		VendorSpecific(311:7): 00000001
		VendorSpecific(311:8): 00000006
		EAPMessage: EAPMessage{Code=3, Identifier=230, Length=4, Type=0, Data=}
		MessageAuthenticator: c60b53958c7734b6f6168e8c33e5ab0c
		SessionTimeout: 13063971
		AcctInterimInterval: 0
		VendorSpecific(14988:8): 31316b2f31316b
```