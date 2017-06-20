What follows is going to change significantly, and this page might not stay up to date 100% throughout the process. The most current (albeit limited) information will always be available from `./ac_telemetry.rb --help`.

At the time of writing, there is no interface for configuration of the app, so the only way to change how it works is to go digging around in the source code. I'd *strongly recommend making a Git branch* before altering the classes outlined below. This will allow you to pull updates and (maybe) merge in your changes if you've got things working the way you like.

Before we start...

## IMPORTANT NOTE ABOUT UDP FLOODING

AC uses UDP, and UDP is stateless! Once you subscribe to updates, AC will start streaming UDP data at your computer. AC will continue to send UDP data, even if you kill the `ac_telemetry.rb` application. This can adversely affect WiFi networks, because they use a shared transmission channel. I have made every effort to make sure the application issues a dismiss before exiting, and I use a static port (9997), so that if the app crashes, you can re-launch it and send the dismiss command. You should still take care to **always issue a dismiss before quitting!**

## How AC UDP Telemetry Works

Read this section. Seriously. Read the whole thing or you'll just be confused later. In order to make the best use of this tool, you'll need to understand a bit about the way AC UDP Telemetry works, so please, just read it.

In summary, clients "subscribe" to updates from AC by sending a `handshake` datagram to the computer/console running AC. This `handshake` contains an operation ID, which specifies the type of updates the client would like to receive.

This is a good point to interject a clarification or two for those that have read the official documentation:

* All subscription requests are called handshakes.
* The handshake-handshake is a specific type of handshake (ugh, headache).
* Despite what the documentation says, you do not _have_ to send a handshake-handshake in order to subscribe to the other type of updates (at least on PS4).

AC specifies four types of handshakes, each of which have their own response type:

| Handshake Type | Response Type      | Frequency       | Description                                                                                                    |
| ---            | ---                | ---             | ---                                                                                                            |
| Handshake      | Handshake Response | Single          | Sent once in response to a handshake-handshake. Contains basic information about the car, driver, and track. |
| Update         | Car Info           | Continuous      | Contains detailed telemetry info, as well as some lap timing information.                                      |
| Spot           | Lap Info           | Event Triggered | Contains driver, car, and lap time information.                                                                |
| Dismiss        | None, duh!         | None            | Tells AC to stop sending updates.                                                                              |

The [AC Remote Telemetry Documentation](https://docs.google.com/document/d/1KfkZiIluXZ6mMhLWfDX1qAGbvhGRC3ZUzjVIt5FQpp4/pub) provides full details about what data is included in each response type. I have gone the extra mile (you're welcome) in commenting my implementation of the structs in the classes found in `/lib/ac_telemetry/bin_formats/`.

## How AC Telemetry (a.k.a. this app) Works

In a nutshell, AC Telemetry does two things:

* Provides a CLI interface to send a handshakes (of all types) to a device running AC.
* Receives responses and writes them to STDOUT after passing them through a formatter.

## Logging Some Telemetry

To start the application, execute it at a terminal prompt, and be sure to pass your device's IP address.

> **PS4 Users**
> 
> To find your PS4 IP:
> 
> 1. Go to Settings
> 2. Network
> 3. View Connection Status
> 4. Look for the value next to IP Address
> 
> **PC Users**
> 
> To find your IP address:
> 
> 1. Open up a cmd prompt
> 2. Type `ipconfig /all`
> 3. Look for your main ethernet adapter
> 4. Realize that if you need these directions, it's unlikely that you'll be able to use this application, sorry

With that information, you should execute the script using something like this:

        $ ./ac_telemetry.rb 10.0.0.152
        Command? [(h)andshake,(u)pdate,(d)ismiss,(q)uit]

Send a handshake by typing "h" and press enter. You should some something similar to this:

        car: ks_bmw_m235i_racing driver: bradleyland, track: ks_vallelunga, config: ks_vallelunga

This is simply a dump of the Handshaker Response from AC. Not terribly exciting.

> **IMPORTANT** The application listens on STDIN for commands, which are executed by typing the desired letter representing a command, and pressing enter. Note that you can submit commands, even if the terminal is streaming telemetry data!

This is cool and all, but you probably want to log some telemetry, and you probably save the data somewhere. Let's do that.

The application writes CLI prompts to STDERR, and telemetry updates to STDOUT, so you can use your standard [IO redirection tricks](http://www.tldp.org/LDP/abs/html/io-redirection.html) to funnel the output elsewhere. For example a command like this will to log telemetry data to a file, while still providing command prompts and updates:

        $ ./ac_telemetry.rb 10.0.0.152 > my-telemetry.log

Running the command above should still show the `Command?` prompt with options. You can enter "u" to start receiving telemetry, and "d" to stop.

Note that the files can get large rather quickly.

## Configuring The Logger

This is the part where I told you things would get messy. Here's the thing:

_There is currently no configuration._ Make a branch and get ready to edit some code.

Sorry :(

On the up-side, this is your chance to learn some Ruby! The classes that log data are pretty straight forward. The flow of data through the app looks like this:

* The main `ac_telemetry.rb` script spins up a thread with a UDP client listening for data on port 9997; I call this the reader.
* While that runs in its own thread, the script dumps a command prompt to the CLI and awaits input; right now, not much is happening, because AC is not sending updates.
* When you type "u [ENTER]" in to the command prompt, the main script fires off a handshake update subscription to AC; at this point, AC starts sending UDP telemetry data.
* As UDP data arrives, it is handed off to `ACTelemetry::Dispatcher`.
* `Dispatcher` detects the type of handshake response that has arrived...
* Uses the appropriate `ACTelemetry::BinFormats` class to unpack it...
* And hands it off to an instance of `ACTelemetry::RecordFormatter` class.
* `RecordFormatter` then formats the `BinFormats::*` object based on its type.

Which leads us to the final destination. To configure the logging output, edit the classes in `lib/ac_telemetry/record_formatters`. Right now, there is one for each type. Ultimately, I'd like to have an interface for registering formatters, with the ability for users to define their own through a configuration interface.

For now, you may find these formatters in various states of disarray, depending upon what I've been logging lately. To understand what data is available in `record`, have a look at the `BinFormats` in /lib/ac_telemetry/bin_formats/. Again, one per handshake response type. Notice a pattern?

For those of you scanning the document, the two files you'll be most interested in are:

* Car telemetry data formatter: `lib/ac_telemetry/record_formatters/rt_car_info.rb`
* Car telemetry data field list: `lib/ac_telemetry/bin_formats/rt_car_info.rb`
