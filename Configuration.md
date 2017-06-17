TeslaCrate - Developed by Simon_Flash (mcsimonflash@gmail.com)  
Current Version: 1.1.0  
Status: Active -> New features and updates are in development  

***

## Overview

The TeslaCrate configuration is broken up into three primary sections: The `teslacrate.core` file in the main directory configuration files in the `configuration` folder, and storage files in the `storage` folder.

> The teslacrate directory is located (from your server root) through config, teslapowered, and finally teslacrate.

The teslacrate.conf file is HOCON formatted (an extension of JSON), so it is important to ensure spacing, braces, quotes, and everything else in the file is configured properly. If a parsing error exists, you will receive an error similar to

> [com.mcsimonflash.sponge.teslacrate.managers.Config:loadConfig:39]: java.io.IOException: configurate.typesafe.config.ConfigException$Parse: Reader: 42: Expecting close brace } or a comma, got end of file

***

## Essential Concepts
TeslaCrate is a complex plugin and can be difficult to understand at first glance. Before jumping into the files themselves, here are a couple essential concepts you need to know to get started.

### Object Values
In many coding languages, there are a couple of variable types that we use often which are given somewhat 'unique' names to the non-developer. Here are the main four you need to know.

#### boolean
A boolean value simply encodes true or false. Examples are, well, `true` and `false`.

#### int
An int, or integer value, is a whole number. Examples are `1`, `9`, `472`, and `-42`.

#### double
A double is a number that has a decimal. Examples are `23.6`, `2398.0`, `4`, and `-.38`.

#### String
A String is essentially a 'string', if you will, of one or more characters. Examples are `"String"`, `"a bunch of words and $ymb0lz"`, and `"7"`. When writing a String as a value, we surround it with the double-quote (`"`) to allow for the use of whitespace and special characters.

However, some characters like the double-quote can mess this system up, as they have have additional meaning. To include the double-quote in a string, we need to escape the character using the backslash ('\'). Examples are `"I said, \"Hello\"!"` and `"This is a backslash: \\"`.

***

## References
In TeslaCrate, a reference is a name identifier used to retrieve something declared in another config. For example, physical keys have an item node that defines the item used as the key. When declaring the item in `items.conf`, the item is given a unique name that is used to reference the item throughout the config. Here's what the above example might look like.

```javascript
//In items.conf
glowstone-item {
    id="minecraft:glowstone"
}

//In keys.conf
magik-key {
    display-name="A magikal key of glowstone"
    physical {
        item=glowstone-item //This references the item named glowstone-item in items.conf
    }
}
```

As the example shows, our key item now references the `glowstone-item` created in `items.conf`. 

***

## Builders
In some cases, it might be easier for us to define a builder instead of a reference. Using the example above, we treat the `item` node as the name of our new item and write the necessary nodes inline. Using the above example,

```javascript
//In keys.conf
magik-key {
    display-name="A magikal key of glowstone"
    physical {
        item { //This opens the item builder
            id="minecraft:glowstone"
        }
    }
}
```

Notice how the item itself is created in the same way - there's still an `id` node that's declared, and if we had a quantity to it we would declare it in the same way.

## Reference vs Builder
From the above, it seems like using the builder is the best way to go, right? No, not exactly. While the builder allows us to create things inline and does take up fewer lines, the result is less dynamic and harder to read. If we wanted to use our glowstone item in multiple keys, rewards, or something else, we'd have to build it *every single time*. By using references, we can re-use that item in multiple locations.

In most cases, there is also an additional variable that may be set as the value for a reference or as some node within a builder. For example, let's look these two rewards, particularly the chance.

```javascript
//In crates.conf

tesla {
    display-name="Tesla Crate"
    rewards {
        reward-reference=50 //Chance of 50 set as the value of a reference
        reward-builder {
            chance=50 //Chance of 50 set in a node within a builder
            display-name="Inline reward via builder"
            rewards {
                ... //We get the idea
            }
        }
    }
}
```

Notice how there are two ways to declare the chance depending on whether you're using a reference or a builder. This concept is also used for things such as the quantity of keys.

***

## Core

### teslacrate.core
The core section contains the configuration and storage directories in addition to the teslacrate.core file and controls the overall settings of TeslaCrate.

#### display-prefix=String
The prefix to be used preceding display messages. Error messages, such as those from commands, use the TeslaCrate prefix for identification. Some™️ restrictions apply.

#### strict-chance-sum=boolean
Only applies to crates with a `chance-sum` metadata value that is different than the calculated sum value. If set to true, the crate will fail to load. If false, only a warning will be shown.

***

## Configuration

### commands.conf
The commands file is used to define any global commands. Though the only node in this section is the `command` node, future updates will increase possibilities allowing this to be significantly more dynamic.

#### command=String
The command to be executed through console. Commands may include or exclude the initial `/`, but for readability the same convention should be used throughout TeslaCrate.

***

### crates.conf
The crates config is the location for all TeslaCrate crates. Each crate is represented by it's name, which is a unique identifier for that crate used in all commands, error message, and key identities. The following sub-nodes exist for each crate.

#### display-name=String (Crate)
The name of the crate when shown in text. If a crate needs to be uniquely identified, such as in commands, the crate name will be shown instead.

#### keys {} 
A map of key references or builders representing the keys used for this crate. The number of keys required can be set as the value of a reference or through the `quantity=int` node of a builder.

#### rewards {}
A map of reward references or builders representing the rewards used for this crate. The chance of a reward can be set as the value of a reference or through the `chance=double` node of a builder.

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
The items section may be used to create any global items. Though this section is rather limited, it will be expanded in the future.

#### id=String
The id of the item in the form `mod-id:item-id`. (ex. `minecraft:glowstone`).

#### quantity=int
The quantity of the item to be used between 1 and 64.

***

### keys.conf
The keys config is used to build keys that usable in multiple crates. Including the node `physical {}` or `virtual {}` defines the key as the specified type.

#### display-name=String (Key)
The name of the key when shown in text. This is also used as the display name of the item for physical keys.

#### virtual {}
This node contains no internal nodes and is only used to define the key type as virtual.

#### physical -> item $
Defines a single reference or builder for the key item. Including this node, or more accurately the parent node, defines the key type as physical. (ex. `item=some-item-reference`)

***

### rewards.conf
The rewards file allows rewards to be defined and used globally across multiple crates. Rewards may contain any combination of commands and/or items, along with various other settings.

#### display-name=String (Reward)
The name of the reward when shown in text, such as in messages to the player defined within a crate.

#### rewards -> commands {}
A map of command references or builders representing the commands used for this reward. The value of a reference currently has no purpose and should be set to 1 to avoid conflicts with future version. (ex. `command-ref=1`)

#### rewards -> items {}
A map of item references or builders representing the items used for this reward. The value of a reference currently has no purpose and should be set to 1 to avoid conflicts with future version. (ex. `item-ref=1`)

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
# Config Version - 1.1.0
#
# For reference, check out the TeslaCrate Wiki
# https://github.com/SimonFlash/TeslaCrate/wiki
#
# For support, check out my Discord server
# https://discordapp.com/invite/4wayq37
```

### Default: teslacrate.core
```javascript
display-prefix="&8&l[&eTesla&6Crate&8&l]&r "
strict-chance-sum=false
```

### Default: commands.conf
```javascript
git-rekt {
    command="msg <player> &eThe gods are not appeased."
}
```

### Default: crates.conf
```javascript
simple {
    display-name="Simple"
    keys {
        basic {
            virtual {}
        }
    }
    rewards {
        diamond {
            chance=1
            rewards {
                commands {
                    diamond {
                        command="give <player> diamond 1"
                    }
                }
            }
        }
    }
}
tesla {
    display-name="Tesla"
    keys {
        weber=1
        meter=2
    }
    metadata {
        chance-sum=10000
        msg-announce="&f<player> &7has won <reward> &7from a &e<crate> &7crate!"
        msg-player="&7You won a <reward> &7from a &e<crate> &7crate!"
    }
    rewards {
        compass=4000
        glowstone=3000
        lightning=2000
        wither-kit {
            chance=1000
            display-name="Wither Kit"
            rewards {
                commands {
                    skulls {
                        command="give <player> skull 3 1"
                    }
                }
                items {
                    soulsand {
                        id="minecraft:soul_sand"
                        quantity=4
                    }
                }
            }
        }
    }
}
```

### Default: items.conf
```javascript
compass {
    id="minecraft:compass"
    quantity=1
}
```

### Default: keys.conf
```javascript
weber {
    display-name="Weber Key"
    physical {
        item {
            id="lever"
        }
    }
}
meter {
    display-name="Meter Key"
    virtual {}
}
```

### Default: rewards.conf
```javascript
compass {
    display-name="Compass"
    rewards {
        items {
            compass=1
        }
    }
}
glowstone {
    display-name="Glowstone"
    rewards {
        items {
            compass {
                id="minecraft:compass"
                quantity=1
            }
        }
    }
}
lightning {
    display-name="Lightning"
    rewards {
        commands {
            git-rekt=1
            smite {
                command="smite <player>"
            }
        }
    }
}
```