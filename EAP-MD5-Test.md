
<img width="661" alt="image" src="https://github.com/talkincode/toughradius/assets/377938/7dc9f754-6033-4c20-9413-991090771659">


```
[2024-01-30T03:12:18+08:00]	INFO	toughradius/radius_auth.go:53	RADIUS Request: 127.0.0.1:65256 => [::]:1812
	Identifier: 234
	Code: Access-Request
	Authenticator: [13 126 66 18 70 240 223 222 189 102 91 48 190 151 23 75]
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
		MessageAuthenticator: 3611bca7d95a3f892964bb58ed87d26b
[2024-01-30T03:12:18+08:00]	INFO	toughradius/radius_eap.go:224	RADIUS Response: => 127.0.0.1:65256
	Identifier: 234
	Code: Access-Challenge
	Authenticator: [13 126 66 18 70 240 223 222 189 102 91 48 190 151 23 75]
	Attributes:
		State: 65b7f892-b98c-6775-9ac6-f943-98395819
		EAPMessage: EAPMessage{Code=1, Identifier=234, Length=22, Type=4, Data=10dead34b11d75774751de3aeb373b3609}
		MessageAuthenticator: db0f4c0c4f5955f2196f37729afb2a26
[2024-01-30T03:12:18+08:00]	INFO	toughradius/radius_auth.go:53	RADIUS Request: 127.0.0.1:65256 => [::]:1812
	Identifier: 235
	Code: Access-Request
	Authenticator: [13 126 66 18 70 240 223 222 189 102 91 48 190 151 23 75]
	Attributes:
		UserName: test01
		NASIdentifier: tradtest
		NASIPAddress: 10.10.10.1
		NASPort: 0
		NASPortID: slot=2;subslot=2;port=22;vlanid=100;
		NASPortType: 32
		CallingStationID: 11:11:11:11:11:11
		CalledStationID: 11:11:11:11:11:11
		State: 65b7f892-b98c-6775-9ac6-f943-98395819
		EAPMessage: EAPMessage{Code=2, Identifier=234, Length=22, Type=4, Data=10f597ceaceede86c274dd996e9ea7e20b}
		MessageAuthenticator: 4a9c3c9eafcd71f8697ee5b58ae3b185
[2024-01-30T03:12:18+08:00]	DEBUG	toughradius/radius_auth.go:304	RADIUS Response: => 127.0.0.1:65256
	Identifier: 235
	Code: Access-Accept
	Authenticator: [13 126 66 18 70 240 223 222 189 102 91 48 190 151 23 75]
	Attributes:
		EAPMessage: EAPMessage{Code=3, Identifier=235, Length=4, Type=0, Data=}
		MessageAuthenticator: a19d88ac57096152d1d29c2da8c73809
		SessionTimeout: 13063660
		AcctInterimInterval: 0
		VendorSpecific(14988:8): 31316b2f31316b

```