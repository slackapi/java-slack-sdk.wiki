The [groovysh](http://www.groovy-lang.org/groovysh.html) is not a fresh tool but still the handiest way to eval Java code on the fly. Let's get started with [jSlack](https://github.com/seratch/jslack) library upon the platform.

## Prerequisites

jSlack depends on Java 8+ APIs. If your JDK is a bit older, upgrade its version in advance.

- [Java SE 8+](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
- [Groovy](http://www.groovy-lang.org/download.html)
  - If you're a macOS user, just run `brew install groovy`

## Start groovysh

Let's invoke your groovysh. The JVM option `-Dorg.slf4j.simpleLogger.defaultLogLevel=debug` is optional (but it will help you a lot to debug your code). Simply `groovysh` works for you.

```bash
$ groovysh -Dorg.slf4j.simpleLogger.defaultLogLevel=debug
Groovy Shell (2.4.7, JVM: 1.8.0_71)
Type ':help' or ':h' for help.
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
groovy:000>
```

## Resolve library dependencies

Groovy has a useful dependency management tool named [Grape](http://docs.groovy-lang.org/latest/html/documentation/grape.html). You can resolve dependencies runtime with it.

```groovy
// resolve jslack library
:i groovy.grape.Grape
Grape.grab(group:'com.github.seratch', module:'jslack', version:'1.6.0')
Grape.grab(group:'org.slf4j', module:'slf4j-simple', version:'1.7.26')
```

`:i` is an alias for `import`. After the above code succeeded, you can import jslack classes.

```groovy
:i com.github.seratch.jslack.*
slack = Slack.getInstance()
```

The following is a real output on my terminal.

```
groovy:000> :i groovy.grape.Grape
===> groovy.grape.Grape
groovy:000> Grape.grab(group:'com.github.seratch', module:'jslack', version:'1.6.0')
===> null
groovy:000> Grape.grab(group:'org.slf4j', module:'slf4j-simple', version:'1.7.26')
===> null
groovy:000> :i com.github.seratch.jslack.*
===> groovy.grape.Grape, com.github.seratch.jslack.*
groovy:000> slack = Slack.getInstance()
===> com.github.seratch.jslack.Slack@5bd82fed
```

Pressing tab key will suggest you the possible methods and attributes to invoke.

```
groovy:000> slack.
methods()   rtm(        send(
groovy:000> slack.
```

Now you're ready to try jSlack on your groovysh. Yay!

## Try Incoming Webhook

The Incoming Webhook is the easiest Slack API. Let's have a go at it.

- https://api.slack.com/incoming-webhooks
- https://api.slack.com/custom-integrations

Prepare a Webhook URL [here](https://my.slack.com/services/new/incoming-webhook/) and load it as `webhookUrl` in the following code:

```groovy
// https://hooks.slack.com/services/T03******/**********************************
webhookUrl = System.getenv("SLACK_WEBHOOK_URL")

:i com.github.seratch.jslack.api.webhook.*
payload = Payload.builder().channel("#general").text("Hello World!").build()
slack.send(webhookUrl, payload)
```

The following is a real output on my terminal (Webhook URL is masked).

```
groovy:000> slack.send(webhookUrl, payload)
[main] DEBUG com.github.seratch.jslack.common.http.SlackHttpClient -
[Request URL]
POST https://hooks.slack.com/services/T03******/**********************************
[Specified Request Headers]
[Request Body]
{"text":"Hello World!","channel":"#general"}
Content-Type: application/json; charset=utf-8
Content Length: 44

[Response Status]
200 OK
[Response Headers]
Content-Type: text/html
Transfer-Encoding: chunked
Connection: keep-alive
Access-Control-Allow-Origin: *
Content-Security-Policy: referrer no-referrer;
Date: Sun, 10 Jul 2016 08:00:08 GMT
Server: Apache
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
Vary: Accept-Encoding
X-Frame-Options: SAMEORIGIN
X-Cache: Miss from cloudfront
Via: 1.1 f8ebfacf2280f8de661be7a1f87ba74e.cloudfront.net (CloudFront)
X-Amz-Cf-Id: pXzUr1ROW0Ql4EbaB9sZWgQPzN8ImsnJzfAnyUFiFu3fpBrkmvEKxQ==
[Response Body]
ok

===> WebhookResponse(code=200, message=OK, body=ok)
```

<img width="298" alt="screen shot 2016-07-10 at 18 01 04" src="https://cloud.githubusercontent.com/assets/19658/16712631/59c3f668-46c8-11e6-9b9e-a9855f71fa28.png">

If you prefer better icon, attachments and footer, jSlack supports all the features of Incoming Webhook. See [the library's test code](https://github.com/seratch/jslack/blob/master/src/test/java/com/github/seratch/jslack/Slack_incomingWebhooks_Test.java ) for details.

## Try API Methods

Slack has many APIs to integrate.

https://api.slack.com/methods

This part expresses you how to do the following things:

- Create a channel named `sandbox`
- Post a message `Hello World!`
- Add a reaction to the message

<img width="682" alt="screen shot 2016-07-10 at 17 34 41" src="https://cloud.githubusercontent.com/assets/19658/16712534/14892616-46c5-11e6-9397-54a3a2e572d3.png">

### Channel Creation

```groovy
// Bots' API token
token = System.getenv("SLACK_BOT_API_TOKEN")

channelName = "sandbox" // human readable channel name
response = slack.methods().channelsCreate { it.token(token).name(channelName).build() }

// or
/*
:i com.github.seratch.jslack.api.methods.request.channels.*
:i com.github.seratch.jslack.api.methods.response.channels.*

request = ChannelsCreateRequest.builder().token(token).name(channelName).build()
response = slack.methods().channelsCreate(request)
*/

// example: C1QAUT999, different from human readable channel name
channelId = response.getChannel().getId()
```

The following is a real output on my terminal (some are masked).

```
groovy:000> response = slack.methods().channelsCreate(request)
[main] DEBUG com.github.seratch.jslack.common.http.SlackHttpClient -
[Request URL]
POST https://slack.com/api/channels.create
[Specified Request Headers]
[Request Body]
token=xoxp-3485157640-348*******-416*******-******&name=sandbox
Content-Type: application/x-www-form-urlencoded
Content Length: 63

[Response Status]
200 OK
[Response Headers]
Content-Type: application/json; charset=utf-8
Transfer-Encoding: chunked
Connection: keep-alive
Access-Control-Allow-Origin: *
Cache-Control: private, no-cache, no-store, must-revalidate
Content-Security-Policy: referrer no-referrer;
Date: Sun, 10 Jul 2016 08:29:43 GMT
Expires: Mon, 26 Jul 1997 05:00:00 GMT
Pragma: no-cache
Server: Apache
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
Vary: Accept-Encoding
X-Accepted-OAuth-Scopes: channels:write,read
X-Content-Type-Options: nosniff
X-OAuth-Scopes: identify,read,post,client,apps,admin
X-Slack-Req-Id: 4367f806-9d5f-42a3-afae-b21af7c8953c
X-XSS-Protection: 0
X-Cache: Miss from cloudfront
Via: 1.1 b806f6693db1b3f1e073418379e32551.cloudfront.net (CloudFront)
X-Amz-Cf-Id: t61RnPiWTrcm6xTK-twVT1ybXuDvfQU3uNJMx2NHA9E0qacR-TWxYA==
[Response Body]
{"ok":true,"channel":{"id":"C1QAUT***","name":"sandbox","is_channel":true,"created":1468139383,"creator":"U03E94***","is_archived":false,"is_general":false,"is_member":true,"last_read":"0000000000.000000","latest":null,"unread_count":0,"unread_count_display":0,"members":["U03E94***"],"topic":{"value":"","creator":"","last_set":0},"purpose":{"value":"","creator":"","last_set":0}}}

===> ChannelsCreateResponse(ok=true, warning=null, error=null, channel=Channel(id=C1QAUT***, name=sandbox, created=1468139383, creator=U03E94***, archived=false, member=true, general=false, lastRead=0000000000.000000, latest=null, unreadCount=0, unreadCountDisplay=0, members=[U03E94***], topic=Topic(value=, creator=, lastSet=0), purpose=Purpose(value=, creator=, lastSet=0)))
```

### Posting a message to the channel

```groovy
// response is the response of the above channel creation API call
// example: C1QAUT999, different from human readable channel name
channelId = response.getChannel().getId()

response = slack.methods().chatPostMessage { it.token(token).channel(channelId).text("Hello World!").build() }

// or 
/*
:i com.github.seratch.jslack.api.methods.request.chat.*
:i com.github.seratch.jslack.api.methods.response.chat.*

request = ChatPostMessageRequest.builder().
  token(token).channel(channelId).text("Hello World!").
  build()
response = slack.methods().chatPostMessage(request)
*/
```

The following is a real output on my terminal (some are masked).

```
[main] DEBUG com.github.seratch.jslack.common.http.SlackHttpClient -
[Request URL]
POST https://slack.com/api/chat.postMessage
[Specified Request Headers]
[Request Body]
token=xoxp-3485157640-348*******-416*******-******&channel=C1QAUT***&text=Hello%20World%21&unfurl_links=false&unfurl_media=false&as_user=false
Content-Type: application/x-www-form-urlencoded
Content Length: 142

[Response Status]
200 OK
[Response Headers]
Content-Type: application/json; charset=utf-8
Transfer-Encoding: chunked
Connection: keep-alive
Access-Control-Allow-Origin: *
Cache-Control: private, no-cache, no-store, must-revalidate
Content-Security-Policy: referrer no-referrer;
Date: Sun, 10 Jul 2016 08:31:32 GMT
Expires: Mon, 26 Jul 1997 05:00:00 GMT
Pragma: no-cache
Server: Apache
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
Vary: Accept-Encoding
X-Accepted-OAuth-Scopes: chat:write:bot,post
X-Content-Type-Options: nosniff
X-OAuth-Scopes: identify,read,post,client,apps,admin
X-Slack-Req-Id: ebb2ad6f-2106-45a4-aa49-79a57b76adff
X-XSS-Protection: 0
X-Cache: Miss from cloudfront
Via: 1.1 b5af8e55f6a9cb57b52430dc88fed3be.cloudfront.net (CloudFront)
X-Amz-Cf-Id: mBsiUne6NO0asDEJKCtm9X2FbJuq6BlIFm-SuoEn2vdaBQRdYl6Jow==
[Response Body]
{"ok":true,"channel":"C1QAUT***","ts":"1468139492.000003","message":{"text":"Hello World!","username":"Slack API Tester","bot_id":"B19M0F***","type":"message","subtype":"bot_message","ts":"1468139492.000003"}}

===> ChatPostMessageResponse(ok=true, warning=null, error=null, channel=C1QAUT***, ts=1468139492.000003, message=Message(type=message, channel=null, user=null, text=Hello World!, ts=1468139492.000003, starred=false, wibblr=false, pinnedTo=null, reactions=null))
```

### Adding a reaction to the message

```groovy
timestamp = response.getMessage().getTs()

response = slack.methods().reactionsAdd { it.token(token).name("smile").channel(channelId).timestamp(timestamp).build() }

// or
/*
:i com.github.seratch.jslack.api.methods.request.reactions.*
:i com.github.seratch.jslack.api.methods.response.reactions.*

request = ReactionsAddRequest.builder().
  token(token).name("smile").channel(channelId).timestamp(timestamp).
  build()

response = slack.methods().reactionsAdd(request)
*/
```

The following is a real output on my terminal (some are masked).

```
groovy:000> response = slack.methods().reactionsAdd(request)
[main] DEBUG com.github.seratch.jslack.common.http.SlackHttpClient -
[Request URL]
POST https://slack.com/api/reactions.add
[Specified Request Headers]
[Request Body]
token=xoxp-3485157640-348*******-416*******-******&name=smile&channel=C1QAUT***&timestamp=1468139492.000003
Content-Type: application/x-www-form-urlencoded
Content Length: 107

[Response Status]
200 OK
[Response Headers]
Content-Type: application/json; charset=utf-8
Transfer-Encoding: chunked
Connection: keep-alive
Access-Control-Allow-Origin: *
Cache-Control: private, no-cache, no-store, must-revalidate
Content-Security-Policy: referrer no-referrer;
Date: Sun, 10 Jul 2016 08:34:26 GMT
Expires: Mon, 26 Jul 1997 05:00:00 GMT
Pragma: no-cache
Server: Apache
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
Vary: Accept-Encoding
X-Accepted-OAuth-Scopes: reactions:write,post
X-Content-Type-Options: nosniff
X-OAuth-Scopes: identify,read,post,client,apps,admin
X-Slack-Req-Id: 1873966d-ce23-46b4-895c-34b517739640
X-XSS-Protection: 0
X-Cache: Miss from cloudfront
Via: 1.1 3fe9151d665eae7e7011e0cf9652cde1.cloudfront.net (CloudFront)
X-Amz-Cf-Id: pH3B1w0zRbu18fdrHpcdBc8K9kacrAcfLM2AkaAwNS6xGX9IpNgLvw==
[Response Body]
{"ok":true}
```

## FAQ

### My groovysh throws MissingPropertyException...

If you got `groovy.lang.MissingPropertyException` even when pasting valid code, try `:clear` and do paste again.

```
ERROR groovy.lang.MissingPropertyException:
No such property: request for class: com.github.seratch.jslack.api.methods.request.reactions.ReactionsAddRequest$ReactionsAddRequestBuilder
groovy:004> :clear
```

See also groovysh's help:

```
groovy:000> :h

For information about Groovy, visit:
    http://groovy-lang.org

Available commands:
  :help      (:h ) Display this help message
  ?          (:? ) Alias to: :help
  :exit      (:x ) Exit the shell
  :quit      (:q ) Alias to: :exit
  import     (:i ) Import a class into the namespace
  :display   (:d ) Display the current buffer
  :clear     (:c ) Clear the buffer and reset the prompt counter
  :show      (:S ) Show variables, classes or imports
  :inspect   (:n ) Inspect a variable or the last result with the GUI object browser
  :purge     (:p ) Purge variables, classes, imports or preferences
  :edit      (:e ) Edit the current buffer
  :load      (:l ) Load a file or URL into the buffer
  .          (:. ) Alias to: :load
  :save      (:s ) Save the current buffer to a file
  :record    (:r ) Record the current session to a file
  :history   (:H ) Display, manage and recall edit-line history
  :alias     (:a ) Create an alias
  :set       (:= ) Set (or list) preferences
  :register  (:rc) Register a new command with the shell
  :doc       (:D ) Open a browser window displaying the doc for the argument

For help on a specific command type:
    :help command
```