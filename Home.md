## Response from the [ADS-B Exchange API](https://www.adsbexchange.com) (for flight tracking)
```jsonc
// Full data
{
	"Id": 10562655,			// int, ID, can change
	"Rcvr": 1,				// int, ID of what receiver logged the data
	"HasSig": true,			// bool, If the aircraft has a signal level
	"Sig": 72,				// int, Signal level (not set if HasSig is false)
	"Icao": "A12C5F",		// hex(6), Identifier broadcast by the aircraft
	"Reg": null,			// string, Aircraft registration number (may be missing)
	"Fseen": "/Date(...)/",	// string/date, First seen
	"Tsecs": 1,				// int, Seconds the aircraft has been tracked for
	"CMsgs": 1,				// int, Number of messages received
	"Alt": 2100,			// int, Altitude in feet at standard pressure
	"Galt": 2080,			// int, Altitude adjusted for local air pressure
	"InHG": 29.8996067,		// float, Air pressure in inches of mercury
	"AltT": 0,				// bool, Indicated altitude (true) (actually 0/1)
	"Lat:": 41.936723,		// float, Latitude over the ground
	"Long": -87.906849,		// float, Longitude over the ground
	"PosTime": 15392651327,	// int, Time position was last reported
	"Mlat": false,			// bool, If position was calculated by MLAT
	"Tisb": false,			// bool, If last message was from TIS-B
	"Spd": 178.2,			// float, Speed in knots
	"SpdTyp": 0,			// int, Speed type, Ground/GroundReversing/Air/TrueAir
	"Trak": 182.9,			// float, Angle clockwise in degrees
	"TrkH": false,			// bool, If Trak is the aircraft's heading
	"Type": null,			// string, Aircraft's model (may be missing)
	"Mdl": null,			// string, Description of aircraft's model (may be missing)
	"Man": null,			// string, Manufacturer's name (may be missing)
	"Year": 0,				// int, Year manufactured (may be missing)
	"Cnum": null,			// string, Aircraft's construction or serial number (may be missing)
	"Op": null,				// string, Name of aircraft's operator (may be missing)
	"OpIcao": null,			// string, ICAO code of operator (may be missing)
	"Sqk": "",				// string, Transponder code (may be empty)
	"Vsi": 3264,			// int, Vertical speed in feet per minute
	"VsiT": 1,				// bool, If vertical speed is geometric (not barometric) (actually 0/1)
	"WTC": 0,				// int, Wake Turbulence, None/Light/Medium/Heavy
	"Species": 0,			// int, Aircraft type, 0-8, see docs
	"EngType": 0,			// int, Type of engine, None/Piston/Turboprop/Jet/Electric
	"EngMount": 0,			// int, Engine placement, 0-5, see docs
	"Engines": null,		// string, Number of engines, usually number (may be missing)
	"Mil": false,			// bool, If aircraft is operated by military
	"Cou": null,			// string, Country the aircraft is registered to
	"From": null,			// string, Code and name of departure airport (user-reported) (may be missing)
	"To": null,				// string, Code and name of destination airport (user-reported) (may be missing)
	"Gnd": false, 			// bool, If the aircraft is grounded (may be missing)
	"Call": null,			// string, Callsign of the aircraft, sometimes jokes (may be missing)
	"CallSus": false,		// bool, If callsign may be incorrect
	"HasPic": false,		// bool, If the aircraft has a pic
	"FlightsCount": 0,		// int, Number of flights recorded
	"Interested": false,	// bool, If aircraft is marked as interesting
	"Help": false,			// bool, If aircraft is transmitting emergency sqwak (may be missing)
	"Trt": 2,				// int, Transponder type, 0-5, see docs
	"TT": null,				// string, Trail type, see docs (may be missing)
	"Talt": 0,				// int, Target altitude (may be missing)
	"Ttrk": 0,				// int, Track or heading set for autopilot or FMS (may be missing)
	"Sat": false,			// bool, If data has been received via SatCom ACARS (may be missing)
	"PosStale": false		// bool, If last position update is older than display timeout (may be missing)
}
// Useful data
{
	"Icao": "A12C5F",		// hex(6), Idntifier broadcast by the aircraft
	"Reg": null,			// string, Aircraft registration number (may be missing)
	"Fseen": "/Date(...)/",	// string/date, First seen
	"Tsecs": 1,				// int, Seconds the aircraft has been tracked for
	"Lat:": 41.936723,		// float, Latitude over the ground
	"Long": -87.906849,		// float, Longitude over the ground
	"PosTime": 15392651327,	// int, Time position was last reported
	"Spd": 178.2,			// float, Speed in knots
	"SpdTyp": 0,			// int, Speed type, Ground/GroundReversing/Air/TrueAir
	"Trak": 182.9,			// float, Angle clockwise in degrees
	"Type": null,			// string, Aircraft's model (may be missing)
	"Mdl": null,			// string, Description of aircraft's model (may be missing)
	"Man": null,			// string, Manufacturer's name (may be missing)
	"Year": 0,				// int, Year manufactured (may be missing)
	"Op": null,				// string, Name of aircraft's operator (may be missing)
	"Vsi": 3264,			// int, Vertical speed in feets per minute
	"Species": 0,			// int, Aircraft type, 0-8, see docs
	"From": null,			// string, Code and name of departure airport (user-reported) (may be missing)
	"To": null,				// string, Code and name of destination airport (user-reported) (may be missing)
	"Gnd": false, 			// bool, If the aircraft is grounded (may be missing)
	"Call": null,			// string, Callsign of the aircraft, sometimes jokes (may be missing)
	"HasPic": false,		// bool, If the aircraft has a pic
	"FlightsCount": 0,		// int, Number of flights recorded
}
```