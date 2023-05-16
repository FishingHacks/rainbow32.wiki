# fn

typedef:
```typescript
interface fn {
    apply(this: fn, thisarg: any, argarray?: any): any;
    call(this: fn, thisarg: any, ...argarray: any[]): any;
    bind(this: fn, thisarg: any, ...argarray: any[]): any;
    readonly name: string;
    readonly length: number;
}
```

an interface representing a function

# array

typedef:
```typescript
interface array<t> {
    readonly length: number;
    [index: number]: t;
    push(...values: t[]): number;
    unshift(...values: t[]): number;
    pop(): void;
    shift(...values: t[]): void;
}
```

an interface representing an array

# promiselike

typedef:
```typescript
interface promiselike<t> {
    then<tres1 = t, tres2 = never>(
        onfulfilled?:
            | ((value: t) => tres1 | promiselike<tres1>)
            | undefined
            | null,
        onrejected?:
            | ((reason: any) => tres2 | promiselike<tres2>)
            | undefined
            | null
    ): promiselike<tres1 | tres2>;
}
```

an interface representing a promise-alike type

# promise

```typescript
interface promise<t> {
    then<tres1 = t, tres2 = never>(
        onfulfilled?:
            | ((value: t) => tres1 | promiselike<tres1>)
            | undefined
            | null,
        onrejected?:
            | ((reason: any) => tres2 | promiselike<tres2>)
            | undefined
            | null
    ): promise<tres1 | tres2>;
    catch<tres = never>(
        onrejected?:
            | ((reason: any) => tres | promiselike<tres>)
            | undefined
            | null
    ): promise<t | tres>;
}
```

an interface representing a promise

# arraylike

typedef:
```typescript
interface arraylike<t> {
    readonly length: number;
    readonly [n: number]: t;
}
```

an interface representing a readonly arraylike object

# arraylikereadable

typedef:
```typescript
interface arraylikereadable<t> {
    readonly length: number;
    [n: number]: t;
}
```

an interface representing a writable arraylike object

# instrument

typedef:
```typescript
type instrument =
    | 'square-wave'
    | 'sine-wave'
    | 'triangle-wave'
    | 'sawtooth-wave'
    | 'noise';
```

a type representing an instrument used for playing sounds

# audio

typedef:
```typescript
interface audio {
    channel1: Uint8Array;
    channel2: Uint8Array;
    channel3: Uint8Array;
    channel4: Uint8Array;
    channel1instrument: instrument;
    channel2instrument: instrument;
    channel3instrument: instrument;
    channel4instrument: instrument;
    length: number;
}
```

an interface representing a playable audio

# sound

typedef:
```typescript
interface sound {
    octave: 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8;
    sound: 'a' | 'b' | 'c' | 'd' | 'e' | 'f' | 'g';
    sharp: boolean;
}
```

an interface representing a sound

# particle

typedef:
```typescript
interface particle {
    end: number;
    pos: vec2;
    image: image;
    gravity: number;
    force: vec2;
    fallsOOB: boolean;
}
```

an interface representing a particle

# vec

typedef:
```typescript
interface vec2 {
    x: number;
    y: number;
}
```

an interface representing a Vector 2

# vec

typedef:
```typescript
interface vec3 {
    x: number;
    y: number;
    z: number;
}
```

an interface representing a Vector 3

# vec

typedef:
```typescript
interface vec4 {
    x: number;
    y: number;
    z: number;
    w: number;
}
```

an interface representing a Vector 4

# imagemask

typedef:
```typescript
interface imagemask {
    width: number;
    height: number;
    buf: uint8array;
}
```

an interface representing an imagemask

# image

typedef:
```typescript
interface image {
    width: number;
    height: number;
    buf: uint8array;
}
```

an interface representing an image

# menuentry

typedef:
```typescript
interface menuentry {
    name: string;
    callback: () => any;
}
```

an interface representing a pausemenu entry

# color

typedef:
```typescript
type color = record<'r' | 'g' | 'b' | 'a', number>;
```

a type representing a rgba color

# colorpalette

typedef:
```typescript
type colorpalette = [
    string,
    string,
    string,
    string,
    string,
    string,
    string,
    string,
    string,
    string,
    string,
    string,
    string,
    string,
    string,
    string,
    string,
    string,
    string,
    string,
    string,
    string,
    string,
    string,
    string,
    string,
    string,
    string,
    string,
    string,
    string,
    string
];
```

a type representing a colorpalette

# button

typedef:
```typescript
type button = 'up' | 'down' | 'left' | 'right' | 'u' | 'i' | 'o' | 'p';
```

a type representing the possible buttons

# userscene

typedef:
```typescript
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

an interface representing the user provided scene description

# scene

typedef:
```typescript
interface scene {
    new <t>(scene: userscene<t>): scene;
    objects: gameobject[];
    addobjects(...obj: gameobject[]): void;
    getobjectbyname(name: string): gameobject | undefined;
    getobjectsbyname(name: string): gameobject[];
    removeobject(object: gameobject): void;
    removeobjects(...objects: gameobject[]): void;
    removeobjectsbyname(name: string): void;
    removeobjectsbynames(...name: string[]): void;
}
```

an interface representing a scene

# scenemanager

typedef:
```typescript
interface scenemanager {
    setscenes(scenes: scene[], defaultselected?: number): void;
    addscene(scene: scene): void;
    changescene(scene: string | number): void;
    getscene(): scene | undefined;
}
```

an interface representing the scene manager

# transform

typedef:
```typescript
interface transform {
    position: vec2;
}
```

an interface representing an object's transform

# component

typedef:
```typescript
interface component<config = void> {
    init(config: partial<config> | undefined, gameobject: gameobject): config;
    update?(config: config, dt: number, gameobject: gameobject): void;
    remove?(config: config, gameobject: gameobject): void;
    readonly name: string;
}
```

an interface representing an component

# gameobjopts

typedef:
```typescript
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
```

an interface representing the user-supplied representation of a gameobject

# componententry

typedef:
```typescript
type componententry<t> = { component: component<t>; config?: partial<t> };
```

an interface representing an component entry

# gameobject

typedef:
```typescript
interface gameobject {
    new (opts: gameobjopts): gameobject;
    readonly name: string;
    readonly lifetime: number;
    transform: transform;
    image: image | animation<image>;
    mask?: imagemask | animation<imagemask>;
    active: boolean;
    addcomponents<t>(components: componententry<t>[]): void;
    removecomponent(component: string): void;
    getcomponent<T extends component<any>>(component: string): T | undefined;
    getcomponentdata<T extends component<any>>(
        component: string
    ): Required<Parameters<T['init']>[0]> | undefined;
    off(name: string, cb: (obj: gameobject, ...args: any[]) => void): void;
    once(name: string, cb: (obj: gameobject, ...args: any[]) => void): void;
    on(name: string, cb: (obj: gameobject, ...args: any[]) => void): void;
    emitevent(name: string, args: any[]): void;
}
```

an interface representing a gameobject

# font

typedef:
```typescript
type font = record<string, imagemask>;
```

a type representing a font

# line

typedef:
```typescript
interface line {
    y: number;
    start: number;
    end: number;
}
```

an interface representing a range of printed characters

# error

typedef:
```typescript
interface error {
    name: string;
    message: string;
    stack?: string;
}
```

an interface representing an error

# gamefile

typedef:
```typescript
interface gamefile {
    name: string;
    init?(): void;
    update?(dt: number): void;
    remove?(): void;
    scenes?: scene[];
}
```

an interface representing a game supplied by the user

# effect

typedef:
```typescript
interface effect<t> {
    update(dt: number, val: t, effect: effect<t> & { value: t }): void;
    init(val: t, effect: effect<t> & { value: t }): void;
    remove(val: t, effect: effect<t> & { value: t }): void;
    name: string;
}
```

an interface representing an effect

# effectfunction

typedef:
```typescript
type effectfunction<t> = effect<t>['update'];
```

an interface representing the update function of an effect

# renderer

typedef:
```typescript
interface renderer<t> {
    update(
        realcolor: color,
        color: number,
        val: t,
        renderer: renderer<t> & { value: t }
    ): color;
    init(val: t, renderer: renderer<t> & { value: t }): void;
    remove(val: t, renderer: renderer<t> & { value: t }): void;
    name: string;
}
```

an interface representing a shader

# rendererfunction

typedef:
```typescript
type rendererfunction<t> = renderer<t>['update'];
```

an interface representing the update function of a shader

# animationframe

typedef:
```typescript
interface animationframe<t> {
    time: number;
    value: t;
}
```

an interface representing a frame in an animation

# animation

typedef:
```typescript
type animation<t> = animationframe<t>[];
```

a type representing an animation

# animationplayer

typedef:
```typescript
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
```

an interface representing the animationplayer

# animationbuilder

typedef:
```typescript
interface animationbuilder<t> {
    addframe(value: t, time: number): animationbuilder<t>;
    build(): animation<t>;
}
```

an interface representing the animationbuilder