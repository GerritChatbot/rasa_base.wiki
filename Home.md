# Highlevel Gerrit architecture logic
```mermaid 
graph TD
user
tester

subgraph data[Events app data]
	GraphQL
end

subgraph Telegram
	bot#1[Gerrit]
	bot#2[Testing bot]
end

subgraph GitHub
	subgraph branches
		main
	end
	subgraph actions
		deploy
		linter
		postman_data[postman data]
	end
	
end

subgraph Digital Ocean
	subgraph production
		cron
		subgraph rb1[rasa bot]
			a[rasa core] <--> b[action server]
		end
	end
 	a --> id[(Postgre Db)]
end

subgraph Local machine
	mr[manual run]
	subgraph testing
		subgraph rb2[rasa bot]
			c[rasa core] <--> d[action server]

		end
	end
 end

subgraph keboola
	subgraph main_flow
		transformation --> id2[(SnowFlake Db)]
	end
end

subgraph PowerBI
	Dashboard
end

user --> bot#1
tester -.- bot#2
bot#2 <-..-> c
bot#1 <----> production
main ----> production
id ---> keboola
id2 --> PowerBI
cron <--fetch script---> data
mr <--fetch script---> data

```