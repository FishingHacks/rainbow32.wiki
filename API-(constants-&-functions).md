# promise

typedef:
```typescript
declare const promise: {
    all<t>(values: promiselike<t>[]): promise<awaited<t>[]>;
    race<T>(values: promiselike<T>[]): promise<awaited<T>>;
    new <t>(
        executor: (
            resolve: (value: t | promiselike<t>) => void,
            reject: (reason?: any) => void
        ) => void
    ): promise<t>;
    reject<t = never>(reason?: any): promise<t>;
    resolve(): promise<void>;
    resolve<t>(value: t | promiselike<t>): promise<t>;
};
```

a promise object

Examples:

```typescript
const p = new promise((res) => settimeout(res, 1000));
const p1 = new promise((res) => settimeout(res, 2000));
const p2 = new promise((res) => settimeout(res, 3000));
await race([p, p1, p2]);
await all([p, p1, p2]);

try {
    await promise.reject(new error('error'));
} catch (e) {
    log(e); // error: error
}
```

# globalthis

An object representing the global scope `this` value

# uint8array

typedef:
```typescript
declare const uint8array: {
    readonly prototype: uint8array;
    new (length: number): uint8array;
    new (array: arraylike<number>): uint8array;
    new (buffer: arraybuffer, byteOffset?: number, length?: number): uint8array;

    /**
     * returns a new array from a set of elements.
     * @param items a set of elements to include in the new array object.
     */
    of(...items: number[]): uint8array;

    /**
     * creates an array from an array-like or iterable object.
     * @param arraylike an array-like or iterable object to convert to an array.
     */
    from(arraylike: arraylike<number>): uint8array;

    /**
     * creates an array from an array-like or iterable object.
     * @param arraylike An array-like or iterable object to convert to an array.
     * @param mapfn A mapping function to call on every element of the array.
     * @param thisarg Value of 'this' used to invoke the mapfn.
     */
    from<t>(
        arraylike: arraylike<t>,
        mapfn: (v: t, k: number) => number,
        thisarg?: any
    ): t;
};
```

an typed array of unsigned 8-bit integers

Examples:

```typescript
const arr = new uint8array(20);
arr[19] = 25;
const newarr = uint8array.from(...arr);
```

# uint8clampedarray

typedef:
```typescript
declare const uint8clampedarray: {
    readonly prototype: uint8clampedarray;
    new (length: number): uint8clampedarray;
    new (array: arraylike<number>): uint8clampedarray;
    new (
        buffer: arraybuffer,
        byteOffset?: number,
        length?: number
    ): uint8clampedarray;

    /**
     * returns a new array from a set of elements.
     * @param items a set of elements to include in the new array object.
     */
    of(...items: number[]): uint8clampedarray;

    /**
     * creates an array from an array-like or iterable object.
     * @param arraylike an array-like or iterable object to convert to an array.
     */
    from(arraylike: arraylike<number>): uint8clampedarray;

    /**
     * creates an array from an array-like or iterable object.
     * @param arraylike An array-like or iterable object to convert to an array.
     * @param mapfn A mapping function to call on every element of the array.
     * @param thisarg Value of 'this' used to invoke the mapfn.
     */
    from<t>(
        arraylike: arraylike<t>,
        mapfn: (v: t, k: number) => number,
        thisarg?: any
    ): t;
};
```

an typed array of unsigned 8-bit integers

Examples:

```typescript
const arr = new uint8clampedarray(20);
arr[19] = 25;
const newarr = uint8clampedarray.from(...arr);
```

# number/tonum

typedef:
```typescript
declare function number(value: any): number;
declare function tonum(value: any): number;
```

tries to turn any value into a number

Examples:

```typescript
log(number(15)); // 15
log(number('15')); // 15
log(number(15n)); // 15
log(number()); // 0
log(number(undefined)); // NaN
```

# tostr

typedef:
```typescript
declare function tostr(value: any): string;
```

turns any value into a string

Examples:

```typescript
log(tostr(null)); // null
log(tostr(undefined)); // undefined
log(tostr({ a: 'b', b: 'a' })); // {"a":"b","b":"a"}
let a = { _a: 'b' };
a.b = a;
log(tostr(a)); // [object Object]
log(tostr(10n)); // 10n
log(tostr('12')); // 12
log(tostr(log)); // function log() { [native code] }
log(tostr()); // undefined
log(tostr(true)); // true
```

# Math operations

typedef:
```typescript
declare function sqrt(x: number): number;
declare function flr(x: number): number;
declare function ceil(x: number): number;
declare function abs(x: number): number;
declare function sin(x: number): number;
declare function cos(x: number): number;
declare function tan(x: number): number;
declare function atan2(x: number): number;
declare function max(...numbers: number[]): number;
declare function min(...numbers: number[]): number;
declare function mid(x: number, y: number, z: number): number;
declare function sgn(x: number): -1 | 1;
declare function dist(x1: number, y1: number, x2: number, y2: number): number;
declare function lerp(p0: number, p1: number, t: number): number;
```

# keys

typedef:
```typescript
declare function keys(obj: object): string[];
```

gets all keys in an object

Examples:

```typescript
log(keys([1, 2, 3])); // ['0', '1', '2']
log(keys({ a: null, b: undefined, c: 10 })); // ['a', 'b', 'c']
```

# pairs/entires

typedef:
```typescript
declare function pairs<t>(o: { [s: string]: t } | arraylike<t>): [string, t][];
declare function entries<t>(
    o: { [s: string]: t } | arraylike<t>
): [string, t][];
```

gets all keys and values in an object

Examples:

```typescript
log(entries([1, 2, 3])); // [['0',1], ['1',2], ['2',3]]
log(entries({ a: null, b: undefined, c: 10 })); // [['a',null], ['b',undefined], ['c',10]]
```

# values

typedef:
```typescript
declare function values<t>(o: { [s: string]: t } | arraylike<t>): t[];
```

Gets all values of an object

Examples:

```typescript
log(entries([1, 2, 3])); // [1, 2, 3]
log(entries({ a: null, b: undefined, c: 10 })); // [null, undefined, 10]
```

# rnd

typedef:
```typescript
export function rnd<t>(value: arraylike<t>): t;
export function rnd(x: string): string;
export function rnd(value: number): number;
```

Gets a random character of a string, a random number between 0 and x (float) or a random value of an arraylike object

Examples:

```typescript
log(rnd(10)); // a value between 0-10, for example 5.12039
log(rnd('abcd')); // a, b, c or d
log(rnd([1, 2, 3])); // 1, 2 or 3
```

# playsound

typedef:
```typescript
declare function playsound(
    sound: sound,
    instrument: instrument,
    vol: number,
    time: number
): promise<void>;
```

plays a sound and returns a promise that resolves when the sound finished playing

examples:

```typescript
await playsound(
    { octave: 4, sound: c, sharp: false },
    'sawtooth-wave',
    0.2,
    0.25
); // plays a sawtooth wave on the frequency of c4 with 20% (audio default) volume for 1/4ths of a second
```

# playaudio

typedef:
```typescript
declare function playaudio(
    audio: audio,
    timePerNote: number,
    vol: number
): promise<void>;
```

plays an audio and returns a promise that resolves when its finished playing

example:
```typescript
while (true) {
    await playaudio(getaudio('bg'), 200, 1); // note: getaudio is a sdk-only feature | plays the audio for 200ms at 100% volume (100% is .2 in playsound)
}
```

# getvolume

typedef:
```typescript
declare function getvolume(): number;
```

returns the current volume as configured in the pause menu

example:
```typescript
function update() {
    print(`volume: ${getvolume()}`);
}
```

# storetofile

typedef:
```typescript
declare function storetofile(obj: any, prefix?: string): void;
```

saves an object

example:
```typescript
function savestate() {
    storetofile(gethealth(), 'health');
    storetofile(getlevel(), 'level');
}
```

# readfromfile

typedef:
```typescript
declare function readfromfile<t>(prefix?: string): t | undefined;
```

saves an object

example:
```typescript
function loadstate() {
    const health = readfromfile<number>('health');
    const level = readfromfile<level>('level');
    sethealth(health);
    setlevel(level);
}
```

# addparticle

typedef:
```typescript
declare function addparticle(
    life: number,
    pos: vec2,
    size: number,
    color: number,
    gravity: number,
    force: vec2,
    oob?: boolean,
    mask?: imagemask
): particle;
```

adds a particle and returns it

example:
```typescript
function spawnexplosion(pos: vec2, color: number) {
    for (let i = 0; i < 20; ++i)
        addparticle(150, pos, 1, color, 0, {
            x: (math.random() - 0.5) * 3,
            y: (math.random() - 0.5) * 3,
        });
}
```

# removeparticle

typedef:
```typescript
declare function removeparticle(p: particle): void;
```

removes a particle

# removeparticles

typedef:
```typescript
declare function removeparticles(): void;
```

Removes all particles

# renderparticles

typedef:
```typescript
declare function renderparticles(): void;
```

Render & updates all particles

# parseimage

typedef:
```typescript
declare function parseimage(img: string): image;
```

parses an image

Examples:

```typescript
const fivebyfivesq = parseimage('5:5:0000000000000000000000000');
```

# parsemask

typedef:
```typescript
declare function parsemask(img: string): image;
```

parses an imagemask

Examples:

```typescript
const weirdchar = parsemask('5:5:1000101110011100111010001');
textutils.addcharmap('✳', weirdchar);
```

# defaultpalette

A constant of type colorpalette containing the default colorpalette

# imageutils

typedef:
```typescript
export const imageutils = {
    cls(): void,
    parseimage(img: string): image,
    applyimagemask(
        image: image,
        mask: imagemask
    ): image,
    applyimagemaskmodifyimage(
        image: image,
        mask: imagemask
    ): image,
    circle(
        radius: number,
        color: number | string
    ): image,
    square(
        width: number,
        height: number,
        color: number | string
    ): image,
    defaultpalettecolorpalette,
    getcolor(
        color: number
    ): record<'a' | 'b' | 'g' | 'r', number>,
    getcurrentpalette(): colorpalette,
    isvalidcolor(color: number): boolean,
    parsemask(mask: string): imagemask,
    putimage(
        x: number,
        y: number,
        image: image
    ): void,
    putimageraw(
        x: number,
        y: number,
        image: image
    ): void,
    setcurrentpalette(
        palette: colorpalette
    ): void,
    stringifyimage(img: image): string,
    stringifymask(
        mask: imagemask
    ): string,
    serializeimage(
        img: image
    ): Uint8Array,
    unserializeimage(
        img: Uint8Array
    ): image,
    imgtopng(
        image: image,
        type?: 'image/png' | 'image/jpeg' | 'image/webp' | undefined
    ): string,
    setoffset(x: number, y: number): void,
    setpixel(
        x: number,
        y: number,
        color: number | string
    ): void,
    line(
        x1: number,
        y1: number,
        x2: number,
        y2: number,
        col: number
    ): void,
};
```

a collection of utilities to interact with images

Examples:

```typescript
const fiveXfiveSq = imageutils.square(5, 5, 10);
const mycircle = imageutils.circle(15, 10);
imageutils.line(10, 10, 20, 20, 15);
imageutils.cls();
imageutils.setpixel(0, 0, 12);
```

# mem

A uint8array representing the memory

Memory Layout:
0x0-0x8: Booleans determining the state of a button (pressed/not pressed)
0x9-0x8ca8: The screen memory with each individual pixel being 1 byte big

# buttons

typedef:
```typescript
declare const buttons: record<button, { down: boolean; press: boolean }>;
```

an object containing all buttons

# stopgame

typedef:
```typescript
declare function stopgame(): void;
```

stops the currently running game

# screen

typedef:
```typescript
declare const screen: {
    height: number;
    width: number;
};
```

an object containing the screen width & height

# scene

typedef:
```typescript
declare const scene: { new <t>(scene: userscene<t>): scene };
interface scene {
    objects: gameobject[];
    addobjects(...obj: gameobject[]): void;
    getobjectbyname(name: string): gameobject | undefined;
    getobjectsbyname(name: string): gameobject[];
    removeobject(object: gameobject): void;
    removeobjects(...objects: gameobject[]): void;
    removeobjectsbyname(name: string): void;
    removeobjectsbynames(...name: string[]): void;
}
interface userscene<t> {
    beforeinit(scene: scene): t;
    afterinit?(config: t, scene: scene): void;
    beforeupdate?(config: t, scene: scene, dt: number): void;
    afterupdate?(config: t, scene: scene, dt: number): void;
    beforeremove?(config: t, scene: scene): void;
    afterremove?(config: t, scene: scene): void;
    objects: gameobject[];
    name: string;
}
```

the scene constructor

# scenemanager

typedef:
```typescript
declare const scenemanager: scenemanager;
interface scenemanager {
    setscenes(scenes: scene[], defaultselected?: number): void; // usually just used internally
    addscene(scene: scene): void;
    changescene(scene: string | number): void;
    getscene(): scene | undefined;
}
```

the scenemanager

Examples:

```typescript
function clearscene() {
    const sc = scenemanager.getscene();
    sc.removeobjects(...sc.objects);
}
function addscene(sc: scene) {
    scenemanager.addscene(sc);
}
function titlescreen() {
    scenemanager.changescene('titlescene');
}
```

# gameobject

typedef:
```typescript
declare const gameobject: {
    new (opts: gameobjopts): gameobject;
};
interface gameobjopts {
    name: string;
    image: image | animation<image> | string;
    mask?: imagemask | animation<imagemask> | string;
    components?: componententry<any>[];
    opacity?: number;
    transform?: partial<transform>;
    customrenderer?: boolean;
    events?: record<string, (obj: gameobject, ...args: any[]) => void>;
    eventsonce?: record<string, (obj: gameobject, ...args: any[]) => void>;
}
interface gameobject {
    readonly name: string;
    readonly lifetime: number;
    transform: transform;
    image: image | animation<image>;
    mask?: imagemask | animation<imagemask>;
    active: boolean;
    addcomponents<t>(components: componententry<t>[]): void;
    removecomponent(component: string): void;
    getcomponent<t extends component<any>>(component: string): t | undefined;
    getcomponentdata<t extends component<any>>(
        component: string
    ): Required<Parameters<t['init']>[0]> | undefined;
    off(name: string, cb: (obj: gameobject, ...args: any[]) => void): void;
    once(name: string, cb: (obj: gameobject, ...args: any[]) => void): void;
    on(name: string, cb: (obj: gameobject, ...args: any[]) => void): void;
    emitevent(name: string, args: any[]): void;
}
```

Examples:

```typescript
add(
    enemies,
    new gameobject({
        name: 'enemy',
        image: getimage('enemy'), // note: this is an sdk-only function
        transform: { position: { x, y } },
        components: [comp(boxcollider), comp(enemycontroller)], // note: enemycontroller is a custom component
        events: {
            collisionenter: enemycollision, // note: enemycollision is a custom event handler
        },
    })
);
```

# createcomponent/component/comp

typedef:
```typescript
declare function createcomponent<t>(
    component: component<t>,
    data?: partial<t>
): componententry<t>;
declare function component<t>(
    component: component<t>,
    data?: partial<t>
): componententry<t>;
declare function comp<t>(
    component: component<t>,
    data?: partial<t>
): componententry<t>;
```

creates a componententry when being supplied with a component and it's config

examples: see above in gameobject

# imagerenderer/boxcollider

the default components.
Typedef props:

```typescript
type configimagerenderer = void;
type configboxcollider = {
    width: number;
    height: number;
    oldCollisions: gameobject[];
};
```

Note: when the `customrenderer` in the `gameobjopts` is not set to true, the imagerenderer component will automatically be added.
The imagerenderer supports animations for images and imagemasks

# util function

## download

typedef:
```typescript
export const download(
    url: string,
    name: string
): void;
```

downloads a url (data urls supported) with a specified filename (iex. `screenshot.png`)

## isontimeout

typedef:
```typescript
export const isontimeout(
    name: string
 ): boolean;
```

checks if a certain namespace is on timeout

## timeout

typedef:
```typescript
export const timeout(
    name: scene,
    ms: number
): void;
```

timeouts a certain namespace

## nextframe

typedef:
```typescript
export const nextframe(): promise<void>;
```

returns a promise that waits for the next frame to occur.

# fonts

an object of type `record<string, font>` that has all fonts (as of right now, default, default_monospace and legacy)

# currenttextmasks

an object of type `font` that has all currently printable characters

# textutils

typedef:
```typescript
export const textutils = {
    addcharmap(
        char: string,
        mask: imagemask
    ): void,
    applycharmap(font: font): void,
    clearcharmap(): void,
    calculatebounds(
        text: string,
        x: number,
        y: number,
        maxWidth: number,
        opts?: {
            spaceWidth?: number;
            centered?: boolean;
        }
    ): line[],
    calculatewidth(
        text: string,
        spaceWidth?: number
    ): number,
    writetext(
        text: string,
        x: number,
        y: number,
        maxWidth: number,
        opts?: {
            color?: number;
            background?: number;
            spaceWidth?: number;
            centered?: boolean;
        }
    ): line[],
};
```

for writetext, calculatewidth and calculatebounds:

for reference for special escape codes, please visit [text escape codes](https://github.com/rainbow32-console/rainbow32/wiki/text-escape-codes)

examples:

```typescript
textutils.clearcharmap();
textutils.applycharmap(fonts.legacy);
textutils.addcharmap('*', my_custom_star);
textutils.writetext('*****', 0, 0, screen.width);
```

# buttonids

an array that evaluates button keys to their ids. use `indexof(buttonids,'<button-key-iex-down>');` to get the id. Type: `button[]`

# square

typedef:
```typescript
declare function square(
    x: number,
    y: number,
    width: number,
    height: number,
    color: number | string,
    mask?: imagemask,
    filled?: boolean
): void;
```

prints a square to the screen

example:
```typescript
square(bulletx, bullety, 2, 2, 20); // creates a white bullet of size 2x2 at (bulletx,bullety)
```

# circle

typedef:
```typescript
declare function circle(
    x: number,
    y: number,
    radius: number,
    color: number | string,
    mask?: imagemask
): void;
```

prints a square to the screen

example:
```typescript
square(bulletx, bullety, 10, 20); // creates a white bullet with a radius of 10 at (bulletx,bullety)
```

# spr

typedef:
```typescript
declare function spr(
    x: number,
    y: number,
    image: image,
    scale?: number,
    dontblend?: boolean
): void;
```

draws a sprite at x, y

example:
```typescript
spr(10, 10, my_img, 1, true); // draws my_img at (10,10) and disabled blending
```

# array methods

typedef:
```typescript
declare function del<t>(arr: t[], value: t): void;
declare function find<t>(
    arr: arraylike<t>,
    predicate: (el: t, i: number) => boolean
): t | undefined;
declare function findindex<t>(
    arr: arraylike<t>,
    predicate: (el: t, i: number) => boolean
): number | undefined;
declare function indexof<t>(arr: arraylike<t>, value: t): number | undefined;
declare function includes<t>(arr: arraylike<t>, value: t): boolean;
declare function reduce<t, k>(
    arr: arraylike<t>,
    cb: (a: k, b: t) => k,
    defaultvalue: k
): k;
declare function filter<t>(
    arr: arraylike<t>,
    predicate: (el: t, index: number, arr: arraylike<t>) => boolean
): t[];
declare function map<t, k>(
    arr: arraylike<t>,
    predicate: (el: t, index: number, arr: arraylike<t>) => k
): k[];
declare function mmap<t, k>(
    arr: arraylikereadable<t>,
    predicate: (el: t, index: number, arr: arraylikereadable<t>) => t
): void;

declare class arraypipe<t> {
    constructor(
        arr: arraylike<t>,
        steps?: {
            type: 'filter' | 'map';
            predicate: (el: t, index: number) => boolean | t;
        }[]
    );

    map<k>(predicate: (el: t, index: number) => k): arraypipe<t>;
    filter(predicate: (el: t, index: number) => boolean): arraypipe<t>;
    execute(): t[];
}
```

note: mmap modifies the array
usage of arraypipe: `const newarr = new arraypipe(<your-array>).map(...).filter(...).filter(...).execute();`
why use arraypipe: arraypipe is more efficient than multiple filter, map or mmap calls

# isarr

typedef:
```typescript
declare function isarr(value: any): value is any[];
```

checks if the value is an array (**WARN**: returns false for arraylike objects, unless its of type array)

# font

typedef:
```typescript
declare function font(font: font | string): void;
```

applies a font

example:
```typescript
font('legacy'); // applies the legacy font
font(fonts.legacy); // applies the legacy font
```

# error

typedef:
```typescript
declare const error: {
    new (message?: string): error;
    (message?: string): error;
    readonly prototype: error;
};
interface error {
    name: string;
    message: string;
    stack?: string;
}
```

create a new error

# pal

typedef:
```typescript
declare function pal(color1?: number, color2?: number): void;
```

swap color1 for color2. If color2 is not specified, color1 just gets reset to color1. If color1 is not specified, all colors return to normal

# palt

typedef:
```typescript
declare function palt(color1: number, transparent: boolean): void;
```

set the transparency from color1. Alias for `pal(color1, transparent?0xff:color1);`

# camera

typedef:
```typescript
declare function camera(x?: number, y?: number): void;
```

moves the camera. If both values aren't specified, the camera returns to 0,0

example:
```typescript
let dx = 0,
    dy = 0;
function update() {
    if (btnp('left')) dx--;
    if (btnp('right')) dx++;
    if (btnp('up')) dy--;
    if (btnp('down')) dy++;
    camera(dx, dy);
}
```

# menu

typedef:
```typescript
declare function menu(index: number, name?: string, callback?: () => void);
```

adds a pausemenu entry. If the name is not specified, it removes the entry

example:
```typescript
function toggledifficulty() {
    if (!buttons.left.press && !buttons.right.press) return;
    difficulty =
        difficulties[
            (difficulties.length +
                indexof(difficulties, difficulty) +
                (buttons.left.press ? -1 : 1)) %
                difficulties.length
        ];
    menu(0, 'difficulty: ' + difficulty, toggledifficulty);
}
function init() {
    menu(0, 'difficulty: ' + diffculty, toggledifficulty);
}
```

# cls

typedef:
```typescript
declare function cls(): void;
```

clears the screen

# setp

typedef:
```typescript
declare function setp(x: number, y: number, color: number): void;
```

sets the pixel at (x,y) to the specified color

# registergame

typedef:
```typescript
declare function registergame(game: gamefile): void;
interface gamefile {
    name: string;

    init?(): void;
    update?(dt: number): void;
    remove?(): void;
    scenes?: scene[];
    defaultScene?: number;
}
```

registers a game. This is the core function of any game. Here you register your scenes, the init, update and remove function
Note: if your browser supports the event 'beforeunload', it should be guaranteed that the remove method is called when the tab is closed.

# btn/btnp

typedef:
```typescript
declare function btn(btn: button): boolean;
declare function btnp(btn: button): boolean;
```

checks if a buttons is active (btn) / checks if this is the first tick a button is held down (btnp, from buttonpress)

# U, D, L, R, u, i, o, p

note: U, D, L and R appear in the sdk as ↑ ↓ ← →. This makes it possible to have a statement that looks like this: `if (btnp(↑))`, which is in reality `if (btnp(U))`.
UDLRuiop are bound to their specific button

# substr/sub

typedef:
```typescript
declare function substr(str: string, start: number, end?: number): string;
declare function sub(str: string, start: number, end?: number): string;
```

takes a substring of a string

# split

typedef:
```typescript
declare function split(str: string, seperator?: string): string[];
```

splits a string at the specified seperator

# cursor

typedef:
```typescript
declare function cursor(x?: number, y?: number): void;
```

moves the cursor (like camera for text. Note that camera still affects text). If both values aren't specified, the cursor returns to 0,0

example:
```typescript
let dx = 0,
    dy = 0;
function update() {
    if (btnp('left')) dx -= 5;
    if (btnp('right')) dx += 5;
    if (btnp('up')) dy -= 5;
    if (btnp('down')) dy += 5;
    cursor(dx, dy);
}
```

# print

typedef:
```typescript
declare function print(
    text: string,
    color?: number,
    background?: number,
    x?: number,
    y?: number,
    spacewidth?: number,
    centered?: boolean
): void;
```

prints text to the screen

example:
```typescript
print('H'.repeat(lives), 26, 0, 60, 0); // prints a heart character (H appears as a heart) for each live with the color 26, background 0 at (60,0)
```

for reference for special escape codes, please visit [text escape codes](https://github.com/rainbow32-console/rainbow32/wiki/text-escape-codes)

# log/logerr/logwarn/loginfo

typedef:
```typescript
declare function log(...args: any[]): void;
declare function logerr(...args: any[]): void;
declare function logwarn(...args: any[]): void;
declare function loginfo(...args: any[]): void;
```

logs data to the console

# count

typedef:
```typescript
declare function count(value: arraylike<any> | string): number;
```

returns the amount of items in an arraylike object

# cursorpos

typedef:
```typescript
declare function cursorpos(): vec2;
```

returns the current cursor position

# settimeout

typedef:
```typescript
declare function settimeout(cb: () => any, ms: number): number;
```

sets a timeout and returns it's ID

# setinterval

typedef:
```typescript
declare function setinterval(cb: () => any, ms: number): number;
```

sets an interval and returns its ID

# clearinterval

typedef:
```typescript
declare function clearinterval(id: number): void;
```

clears a interval by it's ID

# cleartimeout

typedef:
```typescript
declare function cleartimeout(id: number): void;
```

clears a timeout by it's ID

# add

typedef:
```typescript
declare function add<t>(arr: t[], ...values: t[]): void;
```

adds the values to the array

# now

typedef:
```typescript
declare function now(): number;
```

gets the current unix time in ms

# join

typedef:
```typescript
declare function join(arr: arraylike<any>, seperator?: string): string;
```

joins an arraylike object with the seperator (default: ',')

# sleep

typedef:
```typescript
declare function sleep(ms: number): promise<void>;
```

returns a promise that resolves after the specified amount of milliseconds

# type

typedef:
```typescript
declare function type(value: any): string;
```

returns a string representation of the value's type

# line

typedef:
```typescript
declare function line(
    x1: number,
    y1: number,
    x2: number,
    y2: number,
    col: number
): void;
```

draws a line from (x1,y1) to (x2,y2) in color col

# getcolorhex

typedef:
```typescript
declare function getcolorhex(color: number): color;
```

gets the hexadecimal representation of a color

# createeffect

typedef:
```typescript
declare function createeffect<t>(
    name: string,
    update: effectfunction<t>,
    init?:
        | ((
              val: t,
              effect: effect<t> & {
                  value: t;
              }
          ) => void)
        | undefined,
    remove?:
        | ((
              val: t,
              effect: effect<t> & {
                  value: t;
              }
          ) => void)
        | undefined
): effect<t>;
```

creates an effect

example:
```typescript
const custompaletteeffect = createeffect(
    'customcolorpalette',
    noop,
    () => imageutils.setcurrentpalette(customcolorpalette),
    () => imageutils.setcurrentpalette(defaultpalette)
);
```

# applyeffect

typedef:
```typescript
declare function applyeffect<t>(effect: effect<t>, value: t): void;
```

applies an effect

# removeeffect

typedef:
```typescript
declare function removeeffect(effect: effect<any> | string): void;
```

removes an effect

# createrenderer

typedef:
```typescript
declare function createrenderer<t>(
    name: string,
    update: rendererfunction<t>,
    init?:
        | ((
              val: t,
              effect: renderer<t> & {
                  value: t;
              }
          ) => void)
        | undefined,
    remove?:
        | ((
              val: t,
              effect: renderer<t> & {
                  value: t;
              }
          ) => void)
        | undefined
): renderer<t>;
```

creates a shader

# applyeffect

typedef:
```typescript
declare function applyrenderer<t>(effect: renderer<t>, value: t): void;
```

applies an effect

# removeeffect

typedef:
```typescript
declare function removerenderer(effect: renderer<any> | string): void;
```

removes an effect

# effects/renderers

a list of default effects and renderers

effects:

-   screenshake (takes a number as the amount of screenshake)
-   oldcolors (applies the old colorpalette)

renderers:

-   bwcolors (turns everything into black & white colors)

# getanimationframe

typedef:
```typescript
declare function getanimationframe<t>(
    animation: animation<t>,
    timefromstart: number
): t | undefined;
```

gets the current frame of a specified animation

example:
```typescript
const starttime = now();

function update() {
    print(getanimationframe(getanimation('hello world'), now() - starttime)); // note: getanimation is an sdk-only function
}
```

# animationplayer

typedef:
```typescript
declare const animationplayer: {
    new <t>(animation: animation<t>): animationplayer<t>;
    prototype: animationplayer<any>;
};
interface animationplayer<t> {
    start(): void;
    play(): void;
    stop(): void;
    recomputemaxlength(): void;
    getframe(): t | undefined;
    setanimations(animation: animation<t>): void;
    callback(cb?: ((frame: t) => void) | undefined): void;
    toggleplay(): void;
    readonly isplaying: boolean;
}
export interface animationframe<t> {
    time: number;
    value: t;
}
export type animation<t> = animationframe<t>[];
```

creates a new animationplayer

example:
```typescript
const aniplayer = new animationplayer<string>(getanimation('hello world')); // note: getanimation is an sdk-only function

registergame({
    ...,
    afterinit: aniplayer.play.bind(aniplayer),
    update() {
        cls();
        print(aniplayer.getframe());
    },
    afterremove: aniplayer.stop.bind(aniplayer),
})
```

# animationbuilder

typedef:
```typescript
declare const animationbuilder: {
    new <t>(): animationbuilder<t>;
};
interface animationbuilder<t> {
    addframe(value: t, time: number): animationbuilder<t>;
    build(): animation<t>;
}
export interface animationframe<t> {
    time: number;
    value: t;
}
export type animation<t> = animationframe<t>[];
```

creates a new animation builder

example:
```typescript
const _newani = new animationbuilder<imagemask>()
    .addframe(currenttextmasks.H, 500) // note: HFJ and K appear as a heart, a square, the number 2 like seen on a dice and as a shurikane in rainbow32 and the sdk
    .addframe(currenttextmasks.F, 500)
    .addframe(currenttextmasks.J, 500)
    .addframe(currenttextmasks.K, 500)
    .build();
```

# vector functions (vec2/vec2i/vec3/vec3i/vec4/vec4i)

typedef:
```typescript
declare function vec2(x: number, y: number): vec2;
declare function vec2i(x: number, y: number): vec2;
declare function vec3(x: number, y: number, z: number): vec3;
declare function vec3i(x: number, y: number, z: number): vec3;
declare function vec4(x: number, y: number, z: number, w: number): vec4;
declare function vec4i(x: number, y: number, z: number, w: number): vec4;
```

functions to create vector 2-4. The i suffix means that it will floor the number (recommended for screen coordinates). `vec2(10.5,12.9)` => `{x: 10.5, y: 12.9}` | `vec2i(10.5,12.9)` => `{x: 10, y: 12}`

# getcurrentimage/getcurrentimagemask

typedef:
```typescript
declare function getcurrentimage: (
    obj: gameobject
): image;
declare function getcurrentimagemask: (
    obj: gameobject
): imagemask | undefined;
```

returns the current image/imagemask of a gameobject

Example:
```typescript
function getbounds(obj: gameobject) {
    return {
        startx: obj.transform.position.x,
        starty: obj.transform.position.y,
        endx: obj.transform.position.x + getcurrentimage(obj).width,
        endy: obj.transform.position.y + getcurrentimage(obj).height,
    };
}
```