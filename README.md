[![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-v2.0%20adopted-ff69b4.svg)](CODE_OF_CONDUCT.md)

# Solace Try-Me CLI 

The Solace Try-Me CLI (_**stm**_) is a command-line tool designed for messaging and streaming operations. It simplifies tasks like publishing, receiving, and performing request-reply messaging with a Solace PubSub+ Broker, all directly from the command line and without requiring any coding.

![](docrefs/messaging.webp "stm - messaging")

_**stm**_ provides a feature to generate event feeds directly from AsyncAPI documents representing asynchronous applications or APIs (command _**feed**_). These feeds enable seamless streaming of events as specified in the document, entirely code-free. The streamed events include mock payload data, generated using the Faker.js library, ensuring conformity to the data types and formats defined in the document. Additionally, STM's feed functionality allows users to define custom data-generation rules from an extensive library of rule sets, producing realistic values for payload fields across categories such as strings, numbers, personal data, locations, internet, finance, and more.

> **Continue reading this [document](./README.md) to know more about how to use `stm` CLI for messaging.**

---
![](docrefs/eventfeeds.webp "stm - feeds")

`stm` supports a set of operations to generate, configure and run an event feed from an AsyncAPI document corresponding to an asynchronous application or an API (from Event Portal). The goal is to help you quickly set up an event feed on your local machine, configure data generation rules, and run to stream events to a broker. Additionally, you can contribute your feed for community use by following the contribution process (referred to as community or contributed feeds shared on the [Community Event Feeds site](https://github.com/solacecommunity/solace-event-feeds)).

**New in this release:** Event feeds now support AI-powered field mapping to automatically generate realistic data rules and topic parameter mappings. Use the `--ai-enhance` flag with `stm feed generate` or `stm feed configure` commands.

**⚠️ Important:** When using AI enhancement for the first time, you will be prompted to accept a disclaimer regarding data processing by AI models. Your AsyncAPI specification content will be sent to AWS Bedrock services (including Google Gemini and Anthropic Claude) for analysis. Do not include sensitive or proprietary information in AsyncAPI documents used with AI enhancement features.

> **For more details on working with event feeds, please review the [EVENT_FEEDS](./documentation/EVENT_FEEDS.md) documentation.**

----
# `stm` Messaging
The Solace Try-Me CLI is a command line tool used to publish and receive messages from the Solace PubSub+ Broker. Designed to help develop, test and debug Solace PubSub+ services and applications faster without the need to use a graphical interface.

- [Solace Try-Me CLI](#solace-try-me-cli)
- [`stm` Messaging](#stm-messaging)
  - [Documentation](#documentation)
    - [Installation](#installation)
      - [MacOS using Homebrew](#macos-using-homebrew)
      - [Linux (or WSL on Windows) using apt-get](#linux-or-wsl-on-windows-using-apt-get)
      - [Download the Archive](#download-the-archive)
    - [Verify Installation](#verify-installation)
    - [Command Structure](#command-structure)
    - [Command Parameters](#command-parameters)
    - [Command Examples](#command-examples)
    - [Command Persistence](#command-persistence)
  - [Setup `stm` configuration](#setup-stm-configuration)
    - [Use with a Software Broker](#use-with-a-software-broker)
    - [Use with a Cloud Broker](#use-with-a-cloud-broker)
  - [Run `stm` tool](#run-stm-tool)
    - [Working with Software Broker](#working-with-software-broker)
      - [Send and Receive Messages](#send-and-receive-messages)
      - [Request and Reply](#request-and-reply)
      - [Browse a Queue](#browse-a-queue)
    - [Working with Cloud Broker](#working-with-cloud-broker)
  - [Using `stm` to create and modify Broker resources](#using-stm-to-create-and-modify-broker-resources)
    - [Create a Queue](#create-a-queue)
  - [Contributing](#contributing)
    - [Develop](#develop)
        - [Run from build](#run-from-build)
  - [Technology Stack](#technology-stack)
  - [Resources](#resources)
  - [Authors](#authors)
  - [License](#license)

## Documentation

### Installation

#### MacOS using Homebrew

```
brew tap SolaceLabs/stm
brew install stm
```

To upgrade stm
```
brew update
brew upgrade stm
```

#### Linux (or WSL on Windows) using apt-get

Run the following commands to add the SolaceLabs repo to APT

```
echo "deb [arch=amd64 trusted=yes] https://raw.githubusercontent.com/SolaceLabs/apt-stm/master stm main" | sudo tee  /etc/apt/sources.list.d/solace-stm-test.list
```

Install the latest version of `stm`
```
sudo apt-get update
sudo apt-get install stm
```

To upgrade stm
```
sudo apt-get update
apt-get install --only-upgrade stm
```


#### Download the Archive
For manual installation of the tool directly from archives, navigate to [Git Releases](https://github.com/SolaceLabs/solace-tryme-cli/releases), locate the latest release and review the zip files (appropriately named with the target OS name) under **Assets**. Download the right bundle based on your OS and extract the binary/executable. Move the binary/executable file to a folder that is in the *PATH* or update the path to contain the folder where the file is present.

| **For Windows**                                                                                                                                                                                                                                                                                                                        | **For Linux**                                                                                                                                                                                                                                                                                                                                    | **For Mac**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| You will find an extracted binary `stm-win-x64.exe`. Rename it to `stm.exe` (`ren stm-win-x64.exe stm.exe`) and it is ready for use.<br><br>Make sure that either the binary file is copied over to a directory that is in the `%PATH%` or the `%PATH%` is updated with the directory where the binary is present.<br><br>Note that the configuration files created by stm will be stored in `%USERPROFILE%\.stm` folder by default. <br><br>**NOTE:** If you want to use a different directory for storing `stm` artifacts, set the environment variable `STM_HOME` pointing to the full path of the desired folder. <br>set **STM_HOME** =  <new_folder_full_path> | You will find an extracted binary `stm-linux-x64` (`stm-alpine-x64` in the Alpine archive). Rename it to `stm` (`mv stm-linux-x64 stm`) and it is ready for use.<br><br>Make sure that either the binary file is copied over to a directory that is in the `$PATH` or the `$PATH` is updated with the directory where the binary is present.<br><br>Note that the configuration files created by `stm` will be stored in `$HOME/.stm` (or `~/.stm`) folder by default. <br><br>**NOTE:** If you want to use a different directory for storing `stm` artifacts, set the environment variable `STM_HOME` pointing to the full path of the desired folder. <br>export **STM_HOME** =  <new_folder_full_path>| You will find an extracted binary named `stm-macos-arm64` (Apple Silicon, M1 and later) or `stm-macos-x64` (Intel). Rename it to `stm`, for example `mv stm-macos-arm64 stm`.<br><br>MacOS would complain that the executable is from an unidentified developer, run the following command to fix this.<br> <br>`xattr -dr com.apple.quarantine stm`<br><br>Make sure that either the binary file is copied over to a directory that is in the `$PATH` or the `$PATH` is updated with the directory where the binary is present.<br><br>Please note that the configuration files created by `stm` will be stored in `$HOME/.stm` (or `~/.stm`) folder by default. <br><br>**NOTE:** If you want to use a different directory for storing `stm` artifacts, set the environment variable `STM_HOME` pointing to the full path of the desired folder. <br>export **STM_HOME** =  <new_folder_full_path>|


### Verify Installation
Run the version command `stm -v` to ensure that you have downloaded the latest release.
```
$ stm -v
█████╗ █████╗ ██╗    ████╗  ████╗████╗  ████████╗█████╗ ██╗   ██╗    ███╗  ███╗█████╗
█╔═══╝██╔══██╗██║   ██╔═██╗██╔══╝██══╝  ╚══██╔══╝██╔═██╗╚██╗ ██╔╝    ████╗ ███║██╔══╝
█████╗██║  ██║██║   ██████║██║   ███╗      ██║   █████╔╝ ╚████╔╝     ██╔███╔██║███╗
╚══██║██║  ██║██║   ██╔═██║██║   ██╔╝      ██║   ██╔═██╗  ╚██╔╝ ███  ██║╚██╝██║██╔╝
█████║╚█████╔╝█████╗██║ ██║╚████╗████╗     ██║   ██║ ██║   ██║       ██║ ╚╝ ██║█████╗
╚════╝ ╚════╝ ╚════╝╚═╝ ╚═╝ ╚═══╝╚═══╝     ╚═╝   ╚═╝ ╚═╝   ╚═╝       ╚═╝    ╚═╝╚════╝

<version_goes_here>
```

**NOTE:** The version number should match the ```stm``` version you downloaded.


> The `stm` tool automatically checks if a newer version is available whenever a command is executed and notifies the user accordingly.

```
ℹ  info: new version available: v0.0.70, current version: 0.0.69
📢  Download URL: https://github.com/SolaceLabs/solace-tryme-cli/releases/tag/v0.0.70
```


### Command Structure

The following view captures the command hierarchy of the *stm* cli tool.

```

stm
├── -v, --version                   /* output the version number                      */
├── -h, --help                      /* display help for command                       */
├── -he, --help-examples            /* display examples                               */
├── send                            /* execute a send command                         */
├── receive                         /* execute a receive command                      */
├── browse                          /* execute a queue browse command                 */
├── request                         /* execute a request command                      */
├── reply                           /* execute a reply command                        */
├── config                          /* manage command configurations                  */
│   ├── -h, --help                  /* display help for command                       */
│   ├── -he, --help-examples        /* display examples                               */
│   ├── init                        /* initialize command configuration               */
│   ├── list                        /* list command configurations                    */
│   └── delete                      /* delete command configuration                   */
├── manage                          /* manage connection and resources                */
│   ├── -h, --help                  /* display help for command                       */
│   ├── -he, --help-examples        /* display examples                               */
│   ├── connection                  /* manage VPN connection                          */
│   ├── semp-connection             /* manage VPN SEMP connection                     */
│   ├── queue                       /* manage queue                                   */
│   ├── client-profile              /* manage client-profile                          */
│   ├── acl-profile                 /* manage acl-profile                             */
│   └── client-username             /* manage client-username                         */
└── feed                            /* manage event feeds                             */
    ├── -h, --help                  /* display help for command                       */
    ├── preview                     /* Validate and preview an AsyncAPI document      */
    ├── generate                    /* Generate event feed from an AsyncAPI document  */
    ├── configure                   /* Configure event feed rules                     */
    ├── run                         /* Run event feed                                 */
    ├── list                        /* List event feeds                               */
    ├── import                      /* Import an event feed                           */
    ├── export                      /* Export an event feed                           */
    ├── download                    /* Download an event feed                         */
    └── contribute                  /* Contribute to community event feeds            */

```

### Command Parameters

For details on CLI parameters, refer to the [parameters](./documentation/MESSAGING_PARAMETERS.md) guide.

You can also use:
- _-h_ or _--help_ option on the command to see basic parameters.
- _-hm_ or _--help-more_ option on the command to see other (advanced) parameters.


### Command Examples

Refer to the [examples](./documentation/MESSAGING_EXAMPLES.md) guide for sample commands. 

You can use:
- _-he_ or _--help-examples_ option on the command to see corresponding examples.

### Command Persistence

The __stm__ utility supports persisting command settings to a file, that can be referenced by name. In fact, the default configuration file present is populated with messaging and manage comments with default settings.

To know more about configuration file and how to create and manage commands, refer to [configuration](./documentation/CONFIGURATION.md) guide.

## Setup `stm` configuration


### Use with a Software Broker
A software broker installation exposes certain default settings out of the box for messaging and management.

**Messaging**: Broker URL for websocket connection (localhost and port 8008), message VPN (default), client username (default) and password (default). 

**Management**: Broker SEMP URL (localhost and 8080), message VPN (default), semp username (admin) and semp password (admin).

Taking advantage of this, the `stm` tool will automatically create a default configuration when an `stm` command is run without any config reference.  You can review the sample configuration for more details on the settings.

1. Initialize configuration 

```
stm config init
✔  success   success: initialized configuration with default command settings on 'stm-cli-configuration.json' successfully
```

| **Broker Connection**               | **Broker SEMP Connection**                                |
|-------------------------------------|-----------------------------------------------------------|
| **Broker URL:** ws://localhost:8008 | **Broker SEMP URL:** http://localhost:8080/SEMP/v2/config |
| **VPN Name:** default               | **VPN Name:** default                                     |
| **Username:** default               | **SEMP Username:** admin                                  |
| **Password:** default               | **SEMP Password:** admin                                  |

2. If you want to update the settings, you can use the stm manage command.

```
stm manage connection --url ws://localhost:8008 --vpn default --username default --password default
ℹ  info      info: loading 'connection' command from configuration 'stm-cli-config.json'
ℹ  info      info: loading configuration 'stm-cli-config.json'
ℹ  info      info: checking settings for operation - connection
✔  success   success: updated command settings 'connection' on configuration file 'stm-cli-config.json' successfully
```

To update SEMP connection for managing queue, acl-profile, client-profile and client-username:

```
stm manage semp-connection --semp-url http://localhost:8080/SEMP/v2/config --semp-vpn default --semp-username admin --semp-password admin
ℹ  info      info: loading 'sempconnection' command from configuration 'stm-cli-config.json'
ℹ  info      info: loading configuration 'stm-cli-config.json'
ℹ  info      info: checking settings for operation - sempconnection
✔  success   success: updated command settings 'sempconnection' on configuration file 'stm-cli-config.json' successfully
```

**NOTE:** If you want to create additional configuration for a different broker, you can create new configuration by executing the above command with an additional parameter of `--config <CONFIG_NAME>`, and you can refer to the named configuration by specifying them in any of the messaging and management commands.


### Use with a Cloud Broker

Unlike Software Broker, a Cloud Broker requires explicit initialization as the parameters vary from instance to instance. 

Before proceeding, collect information on the following settings from the “Connect” and “Manage” tabs for your Messaging Service in Solace Cloud. 

| **Broker Connection**<br>**(from Connect → “Solace Web Messaging”)**               | **Broker SEMP Connection**<br>**(from Manage → “SEMP - REST API”)**                                |
|-------------------------------------|-----------------------------------------------------------|
| **Broker URL:** <_Broker URL_> | **Broker SEMP URL:** <_Broker SEMP URL_> |
| **VPN Name:** <_VPN Name_>               | **VPN Name:** <_VPN Name_>                                      |
| **Username:** <_User Name_>               | **SEMP Username:** <_User Name_>                                  |
| **Password:** <_Password_>               | **SEMP Password:** <_Password_>                                  |


1. Initialize Configuration

```
stm config init
✔  success   success: initialized configuration with default command settings on 'stm-cli-configuration.json' successfully
```

2. Now, update broker messaging and SEMP connection

To update broker connection settings for messaging commands, you can issue the following command to update the configuration.

```
stm manage connection --url wss://mr-connection-xxxx.messaging.solace.cloud:443 --vpn my-broker --username solace-cloud-client --password xxxxx
ℹ  info      info: loading 'connection' command from configuration 'stm-cli-configuration.json'
ℹ  info      info: loading configuration 'cloud-broker'
ℹ  info      info: checking settings for operation - connection
ℹ  info      info: [1] url of connection changed: ws://localhost:8008 => wss://mr-connection-xxxx.messaging.solace.cloud:443
ℹ  info      info: [2] vpn of connection changed: default => my-broker
ℹ  info      info: [3] username of connection changed: default => solace-cloud-client
ℹ  info      info: [4] password of connection changed: default => xxxxx
⚠  warning   warn: VPN Connection settings changed, this would impact all the messaging commands on the configuration
Changes detected in the settings, do you want to overwrite (y/n): y
✔  success   success: updated command settings 'connection' on configuration file 'stm-cli-configuration.json' successfully
```

To update SEMP connection for managing queue, acl-profile, client-profile and client-username:

```
stm manage semp-connection --semp-url https://mr-connection-xxxx.messaging.solace.cloud:943/SEMP/v2/config --semp-vpn my-broker --semp-username xxx-admin --semp-password xxxxx
ℹ  info      info: loading 'sempconnection' command from configuration 'cloud-broker'
ℹ  info      info: loading configuration 'stm-cli-configuration'
ℹ  info      info: checking settings for operation - sempconnection
ℹ  info      info: [1] sempUrl of sempconnection changed: http://localhost:8080 => https://mr-connection-xxxx.messaging.solace.cloud:943/semp/v2/config
ℹ  info      info: [2] sempVpn of sempconnection changed: default => my-broker
ℹ  info      info: [3] sempUsername of sempconnection changed: admin => xxx-admin
ℹ  info      info: [4] sempPassword of sempconnection changed: admin => xxxxx
⚠  warning   warn: VPN SEMP Connection settings changed, this would impact all the management commands on the configuration
Changes detected in the settings, do you want to overwrite (y/n): y
✔  success   success: updated command settings 'sempconnection' on configuration file 'stm-cli-configuration.json' successfully
```

**NOTE:** If you want to create additional configuration for a different broker, you can create new configuration by executing the above command with an additional parameter of `--config <CONFIG_NAME>`, and you can refer to the named configuration by specifying them in any of the messaging and management commands.


## Run `stm` tool


### Working with Software Broker

Once you complete the `stm` setup process and a configuration is successfully created, you can run the messaging commands. The default configuration already points at the local software broker, so the commands below work out of the box.

#### Send and Receive Messages

This walks through the publish/subscribe pattern. Start the receiver first so it is subscribed before you publish.

``` code
stm receive
ℹ  info: loading configuration 'stm-cli-config.json'
…  connecting to broker [ws://localhost:8008, vpn: default, username: default, password: ******]
✔  success: === stm_recv_b1485ead successfully connected and ready to receive events. ===
ℹ  info: subscribing to solace/try/me
ℹ  info: press Ctrl-C to exit
✔  success: successfully subscribed to topic: solace/try/me
```

On a second window/terminal, you can launch a publisher and see the events received on the receiver.

``` code
stm send
ℹ  info: loading 'send' command from configuration 'stm-cli-config.json'
…  connecting to broker [ws://localhost:8008, vpn: default, username: default, password: ******]
✔  success: === stm_pub_0d68a409 successfully connected and ready to publish events. ===
…  publishing...
✔  success: message published to topic - [Topic solace/try/me], type - BINARY
ℹ  info: Message Properties
Destination:                            [Topic solace/try/me]
ℹ  info: Message Payload (bytes): 101
✔  success: disconnecting from Solace PubSub+ Event Broker...
✔  success: disconnected
✔  success: exiting...
```

At this point, you should see the event received on the receiver.

``` code
✔  success: message Received - [Topic solace/try/me], type - BINARY
ℹ  info: Message Properties
Destination:                            [Topic solace/try/me]
ℹ  info: Message Payload (bytes): 100
```

**NOTE:** `stm` supports a default output mode that prints the destination and the message payload length (not the payload itself). However, if you want more details around message & user properties and payload - explore the other options i.e., `PROPS` to print message properties + just payload length, and `FULL` to print message properties and a pretty-print of the payload.

#### Request and Reply

This walks through the request/reply pattern. Start the replier first so it is subscribed to the request topic (default `solace/try/me/request`) before you send a request.

``` code
stm reply
ℹ  info: loading 'reply' command from configuration 'stm-cli-config.json'
…  connecting to broker [ws://localhost:8008, vpn: default, username: default, password: ******]
✔  success: === stm_rep_7c1a2b3d successfully connected and ready to subscribe to request topic. ===
ℹ  info: subscribing to solace/try/me/request
✔  success: successfully subscribed to request topic: solace/try/me/request
…  === ready to receive requests. ===
```

On a second window/terminal, send a request. The replier responds automatically and the requestor prints the reply it receives.

``` code
stm request
ℹ  info: loading 'request' command from configuration 'stm-cli-config.json'
…  connecting to broker [ws://localhost:8008, vpn: default, username: default, password: ******]
✔  success: === stm_req_9f3e1c07 successfully connected and ready to send requests. ===
…  requesting...
✔  success: request sent on topic solace/try/me/request, type - TEXT
✔  success: reply received, type - TEXT
```

Back on the replier window, you will see the matching request handled:

``` code
✔  success: request received - [Topic solace/try/me/request], type - TEXT
…  replying to request on topic 'solace/try/me/request', type - TEXT
✔  success: reply sent
✔  success: replied.
```

The replier keeps running and answers each request until you stop it with Ctrl-C.

#### Browse a Queue

The `browse` command inspects the messages spooled on a queue without consuming them. Browsing is non-destructive - the messages are read from oldest to newest and remain on the queue, available for normal consumption.

**Prerequisite:** `browse` only shows messages already spooled on the queue, so the queue must exist and contain messages. You can create it and publish a few messages directly to it first (see [Create a Queue](#create-a-queue)):

``` code
stm manage queue --create my-queue
stm send --queue my-queue --count 3
```

``` code
stm browse --queue my-queue
ℹ  info: loading 'browse' command from configuration 'stm-cli-config.json'
…  connecting to broker [ws://localhost:8008, vpn: default, username: default, password: ******]
✔  success: === stm_browse_df6405d5 successfully connected and ready to browse the queue. ===
✔  success: ready to browse messages (non-destructive, messages remain on the queue).
…  waiting for messages...
ℹ  info: press Ctrl-C to exit
✔  success: browsed TEXT message on topic [Topic browse/test/1]
ℹ  message: Payload
hello-browse
```

**NOTE:** `browse` binds to an existing queue only, so unlike `receive` it does not accept topic subscriptions or the `--create-if-missing` option. Use `--output-mode FULL` to inspect message and user properties along with a pretty-printed payload.

**What is and is not supported**

`browse` is a thin wrapper over the Solace `QueueBrowser`, so it inherits that API's capabilities and limits:

**Supported**
- Non-destructive read of a durable **Queue** endpoint - messages stay spooled and remain available for normal consumption.
- Browsing always starts from the **head of the queue** and proceeds oldest to newest. This is the default and only ordering.
- `--window-size` to tune how many messages the broker prefetches to the browser (valid range 1-255, default 50). This only affects prefetch, not where browsing starts.
- `--output-mode DEFAULT | PROPS | FULL` to control how much of each message is printed.

**Not supported**
- **No starting position, offset, or message selector.** You cannot browse from the tail, from a specific message id, or by a selector expression - browsing always begins at the head. (Position-based replay is a `receive`/consumer feature, not a browser one.)
- **No message removal or acknowledgement.** Browsing never deletes or acks messages. To consume messages use `receive`; to remove them use `stm manage queue`.
- **Queue endpoints only.** Topic endpoints are not supported for browsing.
- **No topic subscriptions and no `--create-if-missing`.** `browse` binds to an existing queue only.

Because browsing is stateless, each new `browse` session re-binds and starts again at the current head (the oldest message still spooled at that moment); there is no persisted cursor.

### Working with Cloud Broker

Since the connection parameters are distinct for Cloud Broker, you will have to create a new Try-Me CLI configuration with appropriate connection parameters. You can make the `stm` operations directed to a specific broker by specifying the configuration that holds that broker's connection details by specifying `--config <CONFIG_FILE>` parameter.

At this point, the functionality of messaging commands are same irrespective of local or cloud broker. Try `stm send` and `stm receive` commands with a configuration containing cloud broker.

🎉 You are set! Explore the `feed` command and the full set of parameters that go along with each messaging command.

## Using `stm` to create and modify Broker resources

`stm` supports creation and management of key broker resources relevant to messaging operations, like:
- Client Profile
- ACL Profile
- Client Username and
- Queue

### Create a Queue

The default `stm` configuration has a default a `queue` create command - explore the `manage` -> `queue` setting in the sample configuration file.

You can simply run the command by
```
stm manage queue 
ℹ  info: loading 'queue' command from configuration 'stm-cli-config.json'
✔  success: queue 'stm-queue' created successfully
✔  success: subscription to topic 'solace/try/me' added successfully
✔  success: 1 subscription(s) found on queue stm-queue -
solace/try/me
✔  success: exiting...
```

Of course, if you want to specify queue parameters refer to the parameters of the `stm queue` command and set them appropriately.

Checkout examples of the command by passing `-he` or `--help-examples` parameter.

```
stm manage queue -he
ℹ  info: loading 'queue' command from configuration 'stm-cli-config.json'

Examples:
// execute the default queue command with settings defined on the
// default configuration 'stm-cli-config.json'
stm manage queue

HINT: You can view the default queue command settings 'stm config list --name queue'!

NOTE: The actual operation is determined by the operation parameter - create, update or delete!

// execute a specific queue command from the named configuration
stm manage queue --config cloud-broker --name queue

// execute the default queue command with settings defined on the default
// configuration 'stm-cli-config.json', but with command-line overrides
stm manage queue --update --add-subscriptions solace/try/me "stm/logistics/>"

NOTE: You can override any of the queue parameters
that are applied only for this instance of execution!

// If you want to run a queue entirely based on the command-line parameters
// without any reference to recorded command settings, you can do so by specifying
// requisite parameters in the command-line

stm manage queue --create my-queue --semp-url http://localhost:8080/SEMP/v2/config --semp-vpn default --semp-username admin --semp-password admin --add-subscriptions  stm/cli/topic --list-subscriptions

....
```

Refer to the [examples](./documentation/MESSAGING_EXAMPLES.md) guide for more details.

## Contributing

Contributions are encouraged! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md), and the process for submitting pull requests to us.

### Develop

Recommended version for Node environment:

- v24.\*.\* (the release binaries embed Node.js 24)

``` shell
# Clone
git clone --recurse-submodules git@github.com:SolaceLabs/solace-tryme-cli.git
cd solace-tryme-cli

# Install dependencies
yarn install --frozen-lockfile

# Compiles and hot-reloads for development
yarn run dev

# Compiles and minifies for production
yarn run build

# Creates packages for target platforms
yarn run package

# Optional: To get the latest changes from the feeds site repo: 
git submodule update --remote

```

After a successful build, you will see the binary executable for each system in the `release` directory.

##### Run from build
After running `yarn install --frozen-lockfile` above you can now run from the build using `yarn run index [command]`

```
$ yarn run index

Usage: stm [options] [command]

A Solace Try-Me client for the command line

Options:
  -v, --version         output the version number
  -he, --help-examples  show cli command examples
  -h, --help            display help for command

Commands:
  send [options]        Execute a send command
  receive [options]     Execute a receive command
  browse [options]      Execute a queue browse command
  request [options]     Execute a request command
  reply [options]       Execute a reply command
  config [options]      Manage command configurations
  manage [options]      Manage broker connection and resources

```

## Security Best Practices

When working with this repository, follow these security guidelines:

### Dependency Management
- This project uses Yarn with a lockfile (`yarn.lock`) for reproducible builds
- Always use `yarn install --frozen-lockfile` to install dependencies
- Never modify `yarn.lock` manually
- Check for vulnerabilities regularly: `yarn audit`
- Check for outdated packages: `yarn outdated`

### Installation Safety
- All dependencies use exact version pinning (no ^ or ~ ranges)
- Lifecycle scripts are blocked by default via `.yarnrc`
- If you encounter "Ignored scripts" warnings, this is expected and secure

### Adding New Dependencies
- Always specify exact versions: `yarn add package@1.2.3`
- Never use version ranges: ~~`yarn add package@^1.2.3`~~ ❌
- After adding packages, commit both `package.json` and `yarn.lock`
- Team members run `yarn install --frozen-lockfile` to get exact versions

### For Contributors
- Run `yarn audit` before submitting pull requests
- Do not commit secrets, API keys, or credentials to version control
- Keep dependencies up to date and address security advisories promptly
- Review the [OWASP NPM Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/NPM_Security_Cheat_Sheet.html)

## Technology Stack

- [TypeScript](https://www.typescriptlang.org/)
- [Node.js](https://nodejs.org/en/)
- [PubSub+ JavaScript API](https://docs.solace.com/API-Developer-Online-Ref-Documentation/nodejs/index.html)
- [PubSub+ SEMPv2 API](https://docs.solace.com/API-Developer-Online-Ref-Documentation/swagger-ui/software-broker/config/index.html)
- [Commander.js](https://github.com/tj/commander.js)

## Resources
This is not an officially supported Solace product.

For more information try these resources:
- Ask the [Solace Community](https://solace.community)
- The Solace Developer Portal website at: https://solace.dev

## Authors
See the list of [contributors](https://github.com/SolaceLabs/solace-tryme-cli/graphs/contributors) who participated in this project.

## License
See the [LICENSE](LICENSE.txt) file for details.
