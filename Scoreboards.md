# Animations Configuration Documentation


🔴IMPORTANT❗🔴
🔴IMPORTANT❗🔴

### This is roughly outdated as of update 4.3, you may get some help from it, although an update will be coming shortly

🔴IMPORTANT❗🔴
🔴IMPORTANT❗🔴

This is a YAML configuration file for animations in the context of a scoreboard, which is likely used in a Minecraft server. The purpose of this document is to explain how to configure the animations.

## Global configuration

### `boardTickSpeed`

The configuration file starts with a comment that recommends setting the `boardTickSpeed` to 1 when using animations. This value determines how often the scoreboard will "tick," or update, which includes animation frames.

## Title Animation

### `Title`

This section defines the animation for the scoreboard title. 

#### `defaultAnimation`

The `defaultAnimation` section sets the default animation for the scoreboard title. 

##### `animationSpeed`

`animationSpeed` determines the speed of the animation by setting the number of ticks before the next frame. In this case, the animation will change every 20 ticks.

##### `animation`

`animation` is a list of strings that represents the frames of the animation. Each string represents one frame. The animation will loop through each frame in order. 

For the title animation, each frame is made up of a combination of color codes and text that spells out the phrase "StatsSB" surrounded by arrows. There are four variations of the text, with alternating colors of cyan and green. 

##### Defining your own animations

To define your own animations, you can copy the format of the `defaultAnimation` section and change the name of the new animation, for example:

    coolAnimation1:
      animationSpeed: 20
      animation: 
        - "line"
    coolAnimation2:
      ...

## Line Animation

### `Line`

This section defines the animation for the scoreboard lines. 

#### `defaultAnimation`

The `defaultAnimation` section sets the default animation for the scoreboard lines.

##### `animationSpeed`

`animationSpeed` determines the speed of the animation by setting the number of ticks before the next frame. In this case, the animation will change every 10 ticks.

##### `animation`

`animation` is a list of strings that represents the frames of the animation. Each string represents one frame. The animation will loop through each frame in order.

For the line animation, each frame is made up of a combination of color codes and text that displays the statistics for the player's kills, deaths, and kill/death ratio. The statistics are represented by placeholders that start with a percentage sign followed by a keyword, such as `%kills%`. These placeholders will be replaced with the actual statistics in the scoreboard. The text is surrounded by arrows and a combination of gray and white colors.

##### Defining your own animations

To define your own animations, you can copy the format of the `defaultAnimation` section and change the name of the new animation, for example:

    coolAnimation1:
      animationSpeed: 20
      animation: 
        - "line"
    coolAnimation2:
      ...
