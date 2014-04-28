# Timing Information
ma-timing-obj, one of
- "ma-timing-periodic"
- "ma-timing-calendar"
- "ma-timing-one-off"
- "ma-timing-immediate"
- "ma-timing-ondemand"

```
"ma-timing-periodic" : 
{
	"ma-periodic-start" : "datetime", // optional
	"ma-periodic-end" : "datetime", // optional
	"ma-periodic-interval" : "int"
}

"ma-timing-calendar" : 
{
	"ma-calendar-start" : "datetime", // optional
    "ma-calendar-end" : "datetime", // optional
    "ma-calendar-months" : ["int"], // optional, default 1..12
    "ma-calendar-weekdays" : [""], // optional, default Mon-Sun, possible values: Mon, Tue, Wed, Thu, Fri, Sat Sun
    "ma-calendar-days" : ["int"], // optional, default 1..31
    "ma-calendar-hours" : ["int"], // optional, default 1..24
    "ma-calendar-minutes" : ["int"], // optional, default 0..59
    "ma-calendar-seconds" : ["int"], // optional, default 0..59

}

"ma-timing-one-off" : 
{
	"ma-one-off-time" : "datetime"
}

"ma-timing-immediate"

"ma-timing-ondemand"
```

Randomness: TBD

# Pre-Configuration
```
ma-preconfig-obj : 
{
	"ma-instruction-channel" : {
		"ma-channel-name" : "config-server",
		"ma-channel-target" : "ip:port",
		"ma-channel-certificate" : "xx",
		"ma-channel-timing" : ma-timing-obj
	},
	"ma-agent-id" : "uuid"
}
```

# Configuration
```
get_config request
{
	"session-id" : ""
}

get_config response
{
	"ma-instruction-channel" : ma-channel-obj,
	"ma-keepalive-channel" : ma-channel-obj,
	"ma-config-channel" : ma-channel-obj
}

ma-channel-obj :
{
	"ma-channel-id" : "id",
	"ma-channel-target" : "url",
	"ma-channel-certificate" : "",
	"ma-channel-timing" : ma-timing-obj
}
```

# Registration / Login
```
register_user request
{
	"user_id" : "",
	"password" : "",
	"xp_level" : "",
	"home_country" : ""
}

register_user response (success)
{
	"session_id" : "",
	"registered_device" : "bool"
}

register_device request
{
	"session_id" : "",
	"user_id" : "",
	"device_id" : "",
}

register_device response (success)
{}

login request
{
	"user_id" : "",
	"device_id" : "",
	"password" : ""
}

login response (success)
{
	"session_id" : ""
}


Response on error
{
	"error" : ""
}
```

# Instruction
https://github.com/elnappo/glimpse_supervisor/blob/master/supervisor/command/models.py
```
instruction GET request
{
	"session-id" : ""
}

instruction GET response
{
	"ma-tasks" : [ ma-task-obj ],
	"ma-report-channels" : [ ma-channel-obj ],
	"ma-schedules" : [ ma-schedule-obj ]
}

ma-task-obj : 
{
	"ma-task-id" : "id",
	"ma-task-method" : "",
	"ma-task-options" : {}
}

ma-channel-obj :
{
	"ma-channel-id" : "id",
	"ma-channel-target" : "url",
	"ma-channel-certificate" : "",
	"ma-channel-timing" : ma-timing-obj
}

ma-schedule-obj :
{
	"ma-schedule-id" : "id",
	"ma-schedule-timing" : ma-timing-obj,
	"ma-schedule-task-id" : "id",
	"ma-schedule-report-channel-id" : "id",
	"expected-results" : "",
	"on-success" : "",
	"on-failure" : "",
	"on-error" : "",
	"schedule-on-receive" : "bool",
	"preconditions" :
	{
		"is_android" : "bool",
		"is_ios" : "bool",
		"is_windows" : "bool",
		"is_linux" : "bool",
		"is_macosx" : "bool",
		"is_phone" : "bool",
		"is_tablet" : "bool",
		"is_pc" : "bool",
		"has_gui" : "bool",
		"on_cellular" : "bool",
		"on_wire" : "bool",
		"on_wireless" : "bool",
		"on_wireless" : "bool",
		"on_location" : "",
		"on_location_radius" : "int"
	}
} 
```

Suppressions: TBD


# Keepalive
```
keepalive
{
	"type" : "keepalive",
	"session-id" : "uuid",
	"src-port" : "int"
}
```

# MA to Controller
Logging information: TBD

# Capability and Status Information
TBD

# Reporting Information
```
send_results request
{
	"session-id" : "uuid",
	"ma-report-tasks" : [ ma-report-task-obj ]

}

ma-report-task-obj : 
{
	"ma-report-date" : "datetime",
	"ma-version" : "",
	"ma-task-id" : "uuid",
	"ma-results : [ ma-result-obj ]
}

ma-result-obj :
{
	"ma-result-date" : "datetime",
	"ma-probe-results" : {},
	"ma-peer-results" : {}, 
        "ma-measurement-uuid" : "uuid"
}
```

# Measurements
https://github.com/HSAnet/glimpse_repository/blob/master/repository/reports/models.py
## Ping
```
{
	[ms]
}
```

## UDP Ping
```
{
	[ms]
}
```

## BTC
```
{
	"download" : [kbyte/s],
	"upload" : [kbyte/s]
}
```

## HTTP Download
```
{
	[kbyte/s]
}
```

## UPnP
```
{
	["" : ""]
}
```

## PacketTrains
```
{
	"sending_speed" : int,
	"receiving_speed" : int
}
```
