Getting started with topt-core.

# ApiResponse

Before we actually start tracking stuff, I'll need to explain what an ApiResponse is, cause that name is a bit misleading. It's a promise-like object, but instead of just being resolved or rejected, it has many different ways to be resolved, such as ok, noContent, notFound, internalError, etc. Originally this was just used in the API part of TOPT, but it's been expanded to be the async-object used in topt-core. However, when used outside of HTTP requests, the default is ok for success, and internalError for failure. 

When an ApiResponse is resolved, all callbacks associated with the resolved status of an ApiResponse are also called, similar to how promises worked before await/async. For example:

```typescript
const response: ApiResponse = new ApiResponse();

response.ok(() => {
   console.log(`This response has resolved`);
});

response.resolveOk();
```

There are many different ways an ApiResponse can be resolved, but if you're not using the API part of topt-core, you'll only need to worry about adding callbacks for ok (.ok) and internal errors (.internalError). 

ApiResponses can also be generic, and when resolved ok, will the value resolved with will be passed to the callback. For example:

```typescript
const response: ApiResponse<number> = new ApiResponse<number>();

response.ok((data: number) => {
    console.log(`Response resolved with: ${data}`);
});

response.resolveOk(4);
```


# Actual start

At the core of topt-core, is a class called Core. This Core object is what manages all connections, tracking and data processing. To get raw data from topt, you'll be interacting with the Core object.

## Starting a Core object

```typescript
const core: Core = new Core(serviceID, serverID);
```

The service ID is what you use for everything else to interact with Census, and the serverID is what ID of the server to listen to server-wide events, such as login and out, router destructions, facility captures, anything where we can't listen to a specific set of characters.

```typescript
const connectionStatus: ApiResponse = core.connect();
```

Calling `.connect()` will return an `ApiResponse` that will resolve once the Core object has connected to Census, and all sockets have been setup. You can add a .ok() callback to be called. Technically the `ApiResponse` is really an `ApiResponse<void>`, but the default generic type of an `ApiResponse` is already `void`.

```typescript
connectionStatus.ok(() => {
    core.addOutfit("t1de"); // Track all the players in an outfit
    core.addPlayer("varunda"); // Track a specific player

    core.start(); // Actually start tracking

    core.addOutfit("bwae"); // You can add outfits and players while tracking
});
```

There are two ways to track, you can add a whole outfit, or characters. Both of these return `ApiResponse`s when they've actually been tracked, but in this example I don't add any callbacks. You can add outfits and characters to be tracked anytime after the Core object has been connected(). There is currently no way to remove an outfit or player

## Stat generation

Once you've collected the data you want, there's a couple different reports that can be generated to look at. You've got an outfit report, winter report, and personal report

### Outfit report

An outfit report is an overview of how all tracked players did during an period of time.

### Winter report

A winter report is a quick board of the top players in many different metrics. Most kills, most heals, most revives, most resupplies, etc.

### Personal report

A personal report is an in depth report at how a single individual did during an op. 