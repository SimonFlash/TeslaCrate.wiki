TeslaCrate - Developed by Simon_Flash (mcsimonflash@gmail.com)  
Current Version: 1.1.3  
Status: Active -> New features and updates are in development  

***

## Overview

The TeslaCrate configuration is broken up into three primary sections: The `teslacrate.core` file in the main directory, configuration files in the `configuration` folder, and storage files in the `storage` folder.

> The teslacrate directory is located (from your server root) through config, teslapowered, and finally teslacrate.

The teslacrate.conf file is HOCON formatted (an extension of JSON), so it is important to ensure spacing, braces, quotes, and everything else in the file is configured properly. If a parsing error exists, you will receive an error similar to-

> [com.mcsimonflash.sponge.teslacrate.managers.Config:loadConfig:39]: java.io.IOException: configurate.typesafe.config.ConfigException$Parse: Reader: 42: Expecting close brace } or a comma, got end of file

***

## Data Types
When working with the configuration, you'll use a variety of different data types as values. Though there are plenty more to explore, here are the main four you need to know.

#### boolean
A boolean value simply encodes true or false. Examples are, well, `true` and `false`.

#### int
An int, or integer value, is a whole number. Examples are `1`, `9`, `472`, and `-42`.

#### double
A double is a number that has a decimal. Examples are `23.6`, `2398.0`, `4`, and `-.38`.

#### String
A String is essentially a 'string', if you will, of one or more characters. Examples are `"String"`, `"a bunch of words and $ymb0lz"`, and `"7"`. When writing a String as a value, we surround it with the double-quote (`"`) to allow for the use of whitespace and various other characters. In order to use characters that have an alternative meaning (like the double-quote), the character must be [escaped.](https://docs.oracle.com/javase/tutorial/java/data/characters.html)

***

## Identifiers
Within TeslaCrate, an identifier is used to represent an object (such as an item) in a configuration file. There are two main identifiers: The builder identifier, which is used to create an object, and the reference identifier, which used to insert an existing object. Additional information and examples of these can be found below.

### Builder Identifier
A builder identifier defines an object and assigns it's properties. Let's take a look at an example of an item builder that denotes a stack of wheat.

#### Example - Builder
This example shows a builder for an item.
```javascript
wheat-item { //Opens an item builder named wheat-item
    id="minecraft:wheat"
    quantity=64
}
```
Builders may also be used inside of other builders anywhere that expects an identifier, as in the following example.

#### Example - Inline Builder
This example shows the use of an inline (or nested) builder.
```javascript
wheat-reward { //Opens a reward builder named wheat-reward
    rewards {
        items {
            wheat-item { //Opens an item builder named wheat-item
                id="minecraft:wheat"
                quantity=64
            }
        }
    }
}
```
In the example above, we can see how an item builder is being used inside of a reward builders. Though convenient, the repetitive use of builders can become verbose, inefficient, and difficult to debug. As such, we can instead use references.

***

### Reference Identifier
A reference identifier is used to insert an existing builder into a section of config and follows the format `name=value`. Lets take a look at how we might use references in the wheat-reward example above.

#### Example - Reference
This example redefines the builder version of our wheat reward to use references.
```javascript
//Within items.conf
wheat-item { //Opens an item builder named wheat-item
    id="minecraft:wheat"
    quantity=64
}

//In the location of your reward identifier
wheat-reward {
    rewards {
        items {
            wheat-item=0 //Makes the reference use the original quantity of 64
        }
    }
}
```
Reference identifiers add a bit of an extra step, but they allow you to reuse a builder (in this case our wheat-item) in multiple places throughout the configuration, while using an in-line or nested builder limits the scope to one instance. However, the real power comes from using reference values.

***

### Reference Values
A reference has two parts: The name, and it's value. The value of the reference is used to modify a variable in the original builder. Let's see how this might come into play when using our wheat-reward in a crate.

#### Example - Reference Values
This example shows using reference values to set a reward chance versus using a node within a builder.
```javascript
//With a reference value
farming-crate {
    rewards {
        wheat-reward=10 //Sets the chance variable to 10
    }
}

//With a builder node
farming-crate {
    rewards {
        wheat-reward {
            chance=10
            rewards {
                ...//and so on
            }
        }
    }
}
```
Some reference values, such as `chance` for rewards, can only be declared as a reference value or within an inline builder.

### Singletons
A singleton is a node that requires a single identifier as opposed to a map of identifies. For example, physical keys may only have a single item - it is impossible to have multiple items denote one key. Let's see an example of how this might be used.

#### Example - Singleton
```javascript
//With a reference
farming-key {
    physical {
        item=wheat-item //Set's the physical keys item to wheat-item
    }
}

//With a builder
farming-key {
    physical {
        item {
            ...//Item builder here
        }
    }
}
```
Singleton references do not have a value, so it uses the values set by the base builder.

***

## Core

### teslacrate.core
The core section contains the configuration and storage directories in addition to the teslacrate.core file and controls the overall settings of TeslaCrate.

#### display-prefix=String
The prefix to be used preceding display messages. Error messages, such as those from commands, use the TeslaCrate prefix for identification. Some™️ restrictions apply.

#### error-comments=boolean
Whether or not to append error messages as comments to the node that caused the error. This will replace existing comments associated with the node and cause auto-sorting for the file, which may mess up formatting.

#### strict-chance-sum=boolean
Only applies to crates with a `chance-sum` metadata value that is different than the calculated sum value. If set to true, the crate will fail to load. If false, only a warning will be shown.

***

## Configuration

### commands.conf
The commands file is used to define any global commands. Though the only node in this section is the `command` node, future updates will increase possibilities allowing this to be significantly more dynamic.

The value of a command reference is a String that replaces the term `<value>` in it's command.

#### command=String
The command to be executed through console. Commands may include or exclude the initial `/`, but for readability the same convention should be used throughout TeslaCrate. The term `<player>` will be replaced with the player who redeemed the crate.

***

### crates.conf
The crates config is the location for all TeslaCrate crates. Each crate is represented by it's name, which is a unique identifier for that crate used in all commands, error message, and key identities.

There is currently no situation where a crate would be used as a reference.

#### display-name=String (Crate)
The name of the crate when shown in text. If a crate needs to be uniquely identified, such as in commands, the crate name will be shown instead.

#### keys {} 
A map of key identifiers representing the keys used for this crate. The number of keys required can be set as the value of a reference or through the `quantity=int` node of a builder.

#### rewards {}
A map of reward identifiers representing the rewards used for this crate. The chance of a reward can be set as the value of a reference or through the `chance=double` node of a builder.

#### metadata -> chance-sum=double
The value that all reward chances should add up to. If declared and the sum of all chances is different, a warning will be given or the crate will fail to load based on `config:strict-chance-sum`. To simulate percents, set this value equal to 100.

#### metadata -> cooldown=double
The time, in seconds, a player must wait before using this crate again.

#### metadata -> msg-announce=String
The format used for broadcasting receiving rewards. Use `<crate>` for the display of the crate, `<player>` for the name of the player, and `<reward>` for the display of the reward. If set to `""` or not declared, no announcement will be shown. Rewards that do not have a display name will not be announced.

#### metadata -> msg-player=String
The format used for messaging players receiving rewards. The same placeholders and rules of `msg-announce` apply.

***

### items.conf
The items section may be used to create any global items. Though it is rather limited, it will be expanded in the future.

The value of an item reference will be used as the item's quantity. To retain the default value specified in the builder, set the value to `0`.

#### id=String
The id of the item in the form `mod-id:item-id`. (ex. `minecraft:glowstone`).

#### quantity=int (Item)
The quantity of the item to be used between 1 and 64.

***

### keys.conf
The keys config is used to build keys that usable in multiple crates. Including the node `physical {}` or `virtual {}` defines the key as the specified type.

The value of a key reference is the number of keys required for that crate.

#### display-name=String (Key)
The name of the key when shown in text. This is also used as the display name of the item for physical keys.

#### virtual {}
This node contains no internal nodes and is only used to define the key type as virtual.

#### physical -> item
Defines a singleton reference for the key's item. Including this node, or more accurately the parent node, defines the key type as physical.

#### quantity=int (Key)
The number of keys required for the crate this key is in. This node only applies to inline builders.

***

### rewards.conf
The rewards file allows rewards to be defined and used globally across multiple crates. Rewards may contain any combination of commands and/or items, along with various other settings.

The value of a reward identifiers is the chance of that reward occurring in the crate.

#### chance=Int
The chance of this reward being chosen for a crate. This node only applies to inline builders.

#### display-name=String (Reward)
The name of the reward when shown in text, such as in messages to the player defined within a crate.

#### rewards -> commands {}
A map of command identifiers representing the commands used for this reward.

#### rewards -> items {}
A map of item identifiers representing the items used for this reward. The value of a reference currently has no purpose and should be set to 1 to avoid conflicts with future version.

#### metadata -> announce=boolean
Whether or not to announce this reward if selected. If set to true, this reward will be announced if the crate's `metadata -> msg-announce=String` node is defined. If false, this reward will be messaged to the player if the crate's `metadata -> msg-player=String` node is defined, otherwise it will do nothing.

***

## Storage
The storage directory is used to save internal data on crate locations, the number of virtual keys a player has, and crate cooldowns. Modifying these files, especially while the server is running, is NOT recommended.

### locations.stor
The locations storage holds the locations for each crate instance and are stored in the format `world-name,x,y,z=""`. Though the value itself is not being used to store any information, future updates will support a new 'ability' to make use of it.

### players.stor
The players file contains information for specific players and is sorted by UUID. The `keys {}` node is used to store a map of all virtual keys a player has and their quantity, while the `cooldowns {}` node holds the nanoTime a player last opened a crate. An automated purge system is planned for a future update.

***

## Example Configs

### Config Disclaimer
All default configs start with the following message. It has been removed from the default examples to avoid repetition.
```
# TeslaCrate - Developed by Simon_Flash
# Config Version - 1.1.3
#
# For reference, check out the TeslaCrate Wiki
# https://github.com/SimonFlash/TeslaCrate/wiki
#
# For support, check out my Discord server
# https://discordapp.com/invite/4wayq37
```

### Default Config - teslacrate.core
```javascript
# The prefix used for general messages. Some restrictions apply™
display-prefix="&8&l[&eTesla&6Crate&8&l]&r "
# Adds comments to config nodes that experienced an error during startup. Will overwrite existing comments and may mess up formatting.
error-comments=true
# Applies when a crate has a chance-sum that is different than the actual value. If true, the crate will fail to load. If false, a warning will show
strict-chances=false
```

### Default Config - commands.conf
```javascript
# Command name - the name used in config references and error messages
are-you-not-appeased {
    # Command - the command to be run by the server.
    command="msg <player> &eThe gods are not appeased."
}
```

### Default Config - crates.conf
```javascript
# Crate name - the name used in config references, commands, and error messages
tesla {
    # Display name - the name used in normal messages
    display-name="Tesla"
    # Keys - A list of key identifiers. A reference value represents the quantity of keys
    keys {
        weber=1
        meter=2
    }
    # Metadata - Modifications to the crates settings
    metadata {
        # Chance sum - The expected sum of all reward chances. If set, a message will be shown if theres a difference
        chance-sum=10000
        # Cooldown - The number of seconds a user must wait between uses, in seconds
        cooldown=42
        # Msg announce - The message format used when a reward is announced
        msg-announce="&f<player> &7has won <reward> &7from a &e<crate> &7crate!"
        # Msg player - The message format used when a reward is send to the player
        msg-player="&7You won a <reward> &7from a &e<crate> &7crate!"
    }
    # Rewards - A list of reward identifiers. A reference value represents the chance for that reward
    rewards {
        compass=4000 # This is an example of a reference following name=value
        glowstone=3000
        lightning=2000
        wither-kit { # This opens up a builder for rewards using the same available nodes in addition to chance
            chance=1000
            display-name="Wither Kit"
            rewards {
                commands {
                    skulls {
                        command="give <player> skull 3 1"
                    }
                }
                items {
                    soul-sand {
                        id="minecraft:soul_sand"
                        quantity=4
                    }
                }
            }
        }
    }
}
```

### Default Config - items.conf
```javascript
# Item name - the name used in config references and error messages
compass {
    # Id - the id of the item, which should include the mod id
    id="minecraft:compass"
    # Quantity - the quantity of items given (does not apply to physical keys)
    quantity=1
}
lever {
    id="minecraft:lever"
}
```

### Default Config - keys.conf
```javascript
# Key name - the name used in config references, error messages, storage name for virtual keys, and lore token for physical keys
meter {
    # Display name - the name used in normal message and item name for physical keys
    display-name="Meter Key"
    # Virtual - declares this key as a virtual key
    virtual {}
}
simple {
    display-name="Simple Key"
    virtual {}
}
weber {
    display-name="Weber Key"
    # Physical - declares this key as a physical key
    physical {
        # Item - an item identifier used as the key
        item="lever"
    }
}
```

### Default: rewards.conf
```javascript
# Reward name - the name used is config references and error messages
compass {
    # Display name - the name used in reward messages
    display-name="Compass"
    # Rewards - A list of identifier types. Accepts items and commands (see below)
    rewards {
        # Items - A list of item identifiers. A reference value overwrites the items quantity. Use 0 for the builders quantity.
        items {
            compass=0
        }
    }
}
glowstone {
    display-name="Glowstone"
    rewards {
        items {
            glowstone {
                id="minecraft:glowstone"
                quantity=4
            }
        }
    }
}
lightning {
    display-name="Lightning"
    rewards {
        # Commands - A list of command identifiers. A reference value will replace the term <value> within the command.
        commands {
            are-you-not-appeased=1
            smite {
                command="smite <player>"
            }
        }
    }
    # Metadata - Modifications to the keys settings
    metadata {
        # Announce - Whether this key should be announced. Only applies if the crate has a msg-announce
        announce=false
    }
}
```