[@digital-swing/ripple](../README.md) / [Exports](../modules.md) / RippleConfig

# Interface: RippleConfig

Ripple parameters.

## Table of contents

### Properties

- [color](RippleConfig.md#color)
- [delay](RippleConfig.md#delay)
- [duration](RippleConfig.md#duration)
- [easing](RippleConfig.md#easing)
- [expandOnClick](RippleConfig.md#expandonclick)
- [fadeOutOnClick](RippleConfig.md#fadeoutonclick)
- [followCursor](RippleConfig.md#followcursor)
- [gradient](RippleConfig.md#gradient)
- [initialX](RippleConfig.md#initialx)
- [initialY](RippleConfig.md#initialy)
- [on](RippleConfig.md#on)
- [size](RippleConfig.md#size)
- [target](RippleConfig.md#target)
- [textClip](RippleConfig.md#textclip)
- [toggleDuration](RippleConfig.md#toggleduration)

## Properties

### color

• **color**: `string`

Ripple color.

**`Default Value`**

`#ffffff42`

#### Defined in

[index.ts:14](https://github.com/digital-swing/ripple/blob/55d9216/src/index.ts#L14)

___

### delay

• **delay**: `number`

Lag before the ripple moves.

**`Default Value`**

`0`

#### Defined in

[index.ts:19](https://github.com/digital-swing/ripple/blob/55d9216/src/index.ts#L19)

___

### duration

• **duration**: `number`

Animation duration.

**`Default Value`**

`0`

#### Defined in

[index.ts:24](https://github.com/digital-swing/ripple/blob/55d9216/src/index.ts#L24)

___

### easing

• **easing**: `string`

Easing function.
[GSAP Eases](https://greensock.com/docs/v3/Eases)

**`Default Value`**

`none`

#### Defined in

[index.ts:31](https://github.com/digital-swing/ripple/blob/55d9216/src/index.ts#L31)

___

### expandOnClick

• **expandOnClick**: `boolean`

Whether the ripple should grow when the target is clicked.

**`Default Value`**

`true`

#### Defined in

[index.ts:36](https://github.com/digital-swing/ripple/blob/55d9216/src/index.ts#L36)

___

### fadeOutOnClick

• **fadeOutOnClick**: `boolean`

Whether the ripple should fade out when the target is clicked.

**`Default Value`**

`true`

#### Defined in

[index.ts:41](https://github.com/digital-swing/ripple/blob/55d9216/src/index.ts#L41)

___

### followCursor

• **followCursor**: `boolean`

Whether the ripple should follow the cursor.

**`Default Value`**

`true`

#### Defined in

[index.ts:46](https://github.com/digital-swing/ripple/blob/55d9216/src/index.ts#L46)

___

### gradient

• **gradient**: `boolean`

If the ripple should be a gradient.

**`Default Value`**

`false`

#### Defined in

[index.ts:51](https://github.com/digital-swing/ripple/blob/55d9216/src/index.ts#L51)

___

### initialX

• **initialX**: `string`

Initial horizontal relative position, expressed in percent. e.g.
```
initialX : '30%';
```

**`Default Value`**

`50%`

#### Defined in

[index.ts:60](https://github.com/digital-swing/ripple/blob/55d9216/src/index.ts#L60)

___

### initialY

• **initialY**: `string`

Initial vertical relative position, expressed in percent. e.g.
```
initialY : '30%';
```

**`Default Value`**

`50%`

#### Defined in

[index.ts:69](https://github.com/digital-swing/ripple/blob/55d9216/src/index.ts#L69)

___

### on

• **on**: ``"click"`` \| ``"always"`` \| ``"hover"``

Event that triggers the ripple.

**`Default Value`**

`click`

#### Defined in

[index.ts:74](https://github.com/digital-swing/ripple/blob/55d9216/src/index.ts#L74)

___

### size

• **size**: `string`

Ripple size.

**`Default Value`**

`50px`

#### Defined in

[index.ts:79](https://github.com/digital-swing/ripple/blob/55d9216/src/index.ts#L79)

___

### target

• **target**: `string`

Target selector. e.g.
```
target : '.ripple-text';
```

**`Default Value`**

`.ripple`

#### Defined in

[index.ts:87](https://github.com/digital-swing/ripple/blob/55d9216/src/index.ts#L87)

___

### textClip

• **textClip**: `boolean`

Whether the ripple should apply as a text clip.

**`Default Value`**

`false`

#### Defined in

[index.ts:92](https://github.com/digital-swing/ripple/blob/55d9216/src/index.ts#L92)

___

### toggleDuration

• **toggleDuration**: `number`

Ripple display animation duration in seconds.

**`Default Value`**

`0.1`

#### Defined in

[index.ts:97](https://github.com/digital-swing/ripple/blob/55d9216/src/index.ts#L97)
