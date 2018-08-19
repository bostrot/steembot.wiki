Now the actual core of this repo are the plugins. To add a plugin simply put it in the plugins folder and start the bot. Nothing more you need to do. If you want to add custom configurations add them to the configuration file. There are actually a few guidelines for the plugins.

### Plugin core

It is not much but there are some important things you need to include in your plugin.

Following will create a module and export it to the bot to tell where it should start.

    function echo(bot) {
        this.bot = bot;
        main(bot);
    }
    module.exports = echo;

Now this is the primary queue pusher which adds a new broadcast 
function to the execution queue. You should use this only for steem broadcasts, for everything else use the loadingQueue.
To priorize a task use `.unshift` instead of `.push` which adds the task at the beginning of the queue.

    function main(bot) {
        bot.execQueue.push(
            function(callback) {
                callback("ECHOBOT");
            },
            function(err) {}
        );
    }

Do not forget to include the callback after your task is done. It is needed to tell the queue where we are while you can add a string or integer for later analytics. I recommend to use a string with the plugin's name.

### Configurations

If your plugin needs custom configurations for e.g. API keys language strings etc. put them into `config.js`. This file is required and put through to the plugins automatically. In the specific plugin you just need to add it.

e.g. define API keys and language strings, if possible with the initials of your plugin name. (In this case Googlerino -> go):

    module.exports = {
        /* other strings */
        // Googlerino
        go_apisecret: '123456789QWERTZ',
        go_lang_welcomeMessage: 'Welcome.'
    };

now easily access them in `./plugins/yourPlugin.js`:

    this.bot.config.go_apisecret
    this.bot.go_lang_welcomeMessage