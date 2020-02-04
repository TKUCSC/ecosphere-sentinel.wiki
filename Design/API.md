# API

- [API](#api)
	- [Incoming](#incoming)
		- [Sensory](#sensory)
			- [Receive Data](#receive-data)
		- [Administration](#administration)
	- [Outgoing](#outgoing)

## Incoming

### Sensory

#### Receive Data

**target:** `$sentinel_url/api/log/data
**payload:**
```json
{
	"time": "string:Time",
	"temp": "number:int",
	"pressure": "number:int",
	"humidity": "number:int"
}
```
**responce:**
```json
{
	"success": "number:boolean",
	"message": "string"
}
```

### Administration

**TODO**

## Outgoing

**TODO**
