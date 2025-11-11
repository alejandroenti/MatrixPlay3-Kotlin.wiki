# API Protocols d'Accions

## SERVER CALLS

- "salutation" {
	- "value" : String -> "Hola"
}

- "clientsList" {
	- "clients" : List<ClientData>
}

- "configuration" {
	- "value" : Configuration
}

- "countdown" {
	- "value" : int
}

- "initialPosition" {
	- "objects" : List<GameObject>
}

- "serverData" {
	- "objects" : List<GameObject>
}

- "goalScored" {
	- "scoredBy" : String
}

- "ranking" {
	- "value" : List<Ranking>
}

- "changeBanner" {
	- "banner" : String
}

## CLIENT CALLS

- "requestConfiguration" {
	
}

- "logClient" {
	- "name" : String
	- "type" : String -> "Android" | "Desktop" | Raspberri
	- "avatar" : String
}

- "clientData" {
	- "objects" : List<GameObject>
}