# How to use Tweaks

`Tweaks` contains some useful custom patches for solve various problems.

You have to edit `tweaks.ts` and build it again `npm run build` if you want to apply these tweaks.

## Local IP WebRTC Anonymization for the bot

If you are suffering connection problem with vps server,

You have to disable this option for solve connectivity warning problem.

Open `tweaks.ts` and find this part:

`export const tweaks_WebRTCAnoym: boolean = true;`

and change like this:

`export const tweaks_WebRTCAnoym: boolean = false;`

## GeoLocation overriding for the room

If your bot has wrong location, enable this patch option.

Open `tweaks.ts` and find this part:

```
export const tweaks_geoLocationOverride = {
    patch: false
    ,code: "KR"
    ,lat: 37.5665
    ,lon: 126.978
}
```

and change like this:

```
export const tweaks_geoLocationOverride = {
    patch: true
    ,code: "KR"
    ,lat: 37.5665
    ,lon: 126.978
}
```

If you want set to other location, edit `code` `lat` `lon`.

## Prohibit Double Joinning into the room

If you want to allow double joining, disable this option.

Open `tweaks.ts` and find this part:

```
export const tweaks_doubleJoinBlock: boolean = true;
```

and change like this:

```
export const tweaks_doubleJoinBlock: boolean = false;
```

### Open Chromium engine as Headless mode

If you don't want to open the bot as headless mode, disable this option.

Open `tweaks.ts` and find this part:

```
export const tweaks_headlessMode: boolean = true;
```

and change like this:

```
export const tweaks_headlessMode: boolean = false;
```