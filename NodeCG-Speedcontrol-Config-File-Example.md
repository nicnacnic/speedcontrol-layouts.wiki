The following is an example of a complete NodeCG Speedcontrol config file, in case you're having trouble installing these layouts.
```bash
{
	"language": "en",
	"twitch": {
		"enabled": false,
		"clientID": "CLIENT_ID",
		"clientSecret": "CLIENT_SECRET",
		"redirectURI": "http://localhost:9090/nodecg-speedcontrol/twitchauth",
		"streamTitle": "Game: {{game}} - Category: {{category}} - Players: {{players}}",
		"streamDefaultGame": "Games + Demos",
		"ffzIntegration": false
	},
	"schedule": {
		"defaultURL": "https://horaro.org/event/schedule",
		"disableSpeedrunComLookup": false,
		"customData": [{
			"name": "Host",
			"key": "host",
			"ignoreMarkdown": false
		}]
	},
	"oengus": {
		"defaultMarathon": "SHORTNAME",
		"useJapanese": false,
		"disableSpeedrunComLookup": false
	},
	"customData": {
		"player": [{
			"name": "Pronouns",
			"key": "pronouns"
		}]
	}
}
```