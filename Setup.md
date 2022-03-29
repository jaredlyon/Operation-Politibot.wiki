### Setup:
Make a copy of `config-example.json` named `config.json` and fill in the needed fields. You'll also need the latest `node.js`, and `rethinkdbdash` packages installed; however, the current version of the bot uses `discord.js` **version 12**. Any helpful external documentation is listed below:
- Discord.js v12: https://discord.js.org/#/docs/main/v12/general/welcome
- Node.js: https://nodejs.org/en/
- RethinkDB: https://rethinkdb.com/

*Note that the current bot version was built to link with a server hosted on an external machine that runs Ubuntu 18.04.*

### Initializing the Database:
Once both the bot and RethinkDB are running, verify that the bot has successfully connected to the server and returned confirmations for the entirety of the table pool; these messages should be visible in the console. Once complete, run the `dbinit` command in all servers that the bot is in; this will create the user accounts for the guilds. However, this command will not function properly if any of the database tables have not been initialized or connected properly.
