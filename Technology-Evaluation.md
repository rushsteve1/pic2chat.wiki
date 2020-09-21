This is a surface-level evaluation of the possible technologies we could
use for this project, and the types of decisions we'd need to make. Most
of this evaluation is done based on my own memory and experience, and
with relatively little research. So take everything with a big pinch of
salt.

If you have any additional thoughts or recommendations (or if something
is wrong) **please** say something. I am personally not sold on any
particular technology and would love to learn something new\!

# Project Architecture

## Mobile App

A mobile app is closest to the original concept of Pictochat, which was
originally on the DS, and it's what I had in mind when I came up with
this project.

This option is generally what the rest of this document assumes, but I
do present some more options.

| Pros                                                 | Cons                                                |
| ---------------------------------------------------- | --------------------------------------------------- |
| Fits in better with the standard chat app experience | Doesn't support all platforms                       |
| Closer to the original Pictochat in concept          | Touchscreens can be harder to work with             |
|                                                      | Publishing to App Stores is difficult and expensive |

## Website

A website is of course the most flexible, and especially so if we go for
the [2.2](#Progressive%20Web%20App) route.

| Pros                                         | Cons                   |
| -------------------------------------------- | ---------------------- |
| Easy to distribute                           | Not "native" feeling   |
| Supports all platforms (mostly)              | Hard-requires internet |
| Less separation between frontend and backend |                        |

# Frontend

The frontend of the project is the part that the user actually interacts
with. It is visible and tangible to the user, so must be responsive and
pleasant to use.

## Cross-Platform Toolkit

A cross platform toolkit would make development simpler since we would
only have to create one app instead of two. Basically the toolkit
provides a single system to work with iOS and Android.

| Pros                                 | Cons                                   |
| ------------------------------------ | -------------------------------------- |
| Works on both iOS and Android        | Not fully integrated with the platform |
| One codebase                         |                                        |
| Often uses more "familiar" languages |                                        |
|                                      |                                        |

### Expo / React Native

  - <https://expo.io/>
  - <https://reactnative.dev/>

| Pros                          | Cons                     |
| ----------------------------- | ------------------------ |
| Fast feedback                 | JavaScript               |
| Pleasant developer experience | Eclectic library support |
| Native-ish widgets            |                          |

### Cordova / Capacitor

  - <https://cordova.apache.org/>
  - <https://capacitorjs.com/>

| Pros                        | Cons                         |
| --------------------------- | ---------------------------- |
| Supports all web frameworks | JavaScript                   |
|                             | Terrible tooling and plugins |
|                             | Split ecosystem              |
|                             | Non-native                   |
|                             | Slow                         |

### Xamarin

  - <https://dotnet.microsoft.com/apps/xamarin>

| Pros                    | Cons                                     |
| ----------------------- | ---------------------------------------- |
| Supports .NET Ecosystem | Questionable support                     |
| C\# (if you're a fan)   | Support for .NET on some platforms is eh |

### Flutter

  - <https://flutter.dev/>

| Pros             | Cons                 |
| ---------------- | -------------------- |
| Fast Feedback    | Dart                 |
| Good performance | Not fully "native"   |
|                  | Still in Beta        |
|                  | Poor library support |

## Progressive Web App

[Progressive Web
Apps](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps)
are web applications that can be "installed" onto phones and pretend
like they are native apps, while still being full websites.

| Pros                                      | Cons                              |
| ----------------------------------------- | --------------------------------- |
| Supports all web frameworks               | Mixed support on iOS and Android  |
| Middleground between an app and website   | Sorta needs internet at all times |
| Web-Assembly opens a lot of possibilities | Not in app stores (but can be)    |
|                                           | New-ish standard                  |

# Backend

The backend of the application is what drives the frontend, providing it
with the data required to function. In short it is the "business logic"
of the application.

## Custom Built

A custom-built backend would provide us the maximum amount of
flexibility, but we'd have to develop and deploy it ourselves.

The key decision we'd have to make is what language we'd use, because we
can use basically anything.

| Pros                                              | Cons                             |
| ------------------------------------------------- | -------------------------------- |
| Maximum flexibility                               | We'd have to develop it          |
| Self-hosted                                       | Self-hosted                      |
| Might add to the project for grading              | Possibly costs money for hosting |
| Can be done in any language and framework we like |                                  |

### Python

  - <https://www.python.org/>

| Pros                 | Cons                            |
| -------------------- | ------------------------------- |
| Easy language        | Slow                            |
| Well known           | Cumbersome for large projects   |
| Good library support | Difficult to deploy             |
|                      | Mixed bag of package management |
|                      | Eh concurrency                  |
|                      | Poor documentation              |

### Ruby

  - <https://www.ruby-lang.org/>

| Pros                                  | Cons                         |
| ------------------------------------- | ---------------------------- |
| Easy language                         | Slow                         |
| Good set of Web Development libraries | Slightly difficult to deploy |
| Good package management               | Bad concurrency              |
|                                       | Eh documentation             |

### Rust

  - <https://rust-lang.org>

| Pros                    | Cons                 |
| ----------------------- | -------------------- |
| Fast                    | Difficult language   |
| Good package management | Fast moving language |
| Good set of libraries   | Async is immature    |
| Easy to deploy          |                      |
| Decent concurrency      |                      |
| Great documentation     |                      |

### Elixir

  - <https://elixir-lang.org>

| Pros                    | Cons                     |
| ----------------------- | ------------------------ |
| Very good concurrency   | Relatively niche         |
| Decent set of libraries | Functional programming   |
| OK speed                | Mixed bag for deployment |
| Good package management |                          |

### Other Options

  - Crystal
  - C / C++
  - Clojure
  - Lisp / Scheme

And more\!

## Software as a Service / Off the Shelf

Using a Software as a Service platform, or an "off the shelf" existing
software, would save us from having to develop our own solution. But
we'd lose in flexibility and possibly spend more time learning the
platform than it would take to develop it ourselves.

| Pros                              | Cons                                           |
| --------------------------------- | ---------------------------------------------- |
| One less thing we have to develop | Lack of control and flexibility                |
| High scalabiliy and availability  | Possibly costs money                           |
|                                   | Might take longer to learn than a custom-built |

### Firebase

  - <https://firebase.google.com>

| Pros             | Cons              |
| ---------------- | ----------------- |
| Fully Featured   | Vendor lock-in    |
| High performance | Mediocre database |
|                  | Google            |

### Supabase

  - <https://supabase.io>

| Pros                           | Cons                |
| ------------------------------ | ------------------- |
| Open source                    | Still in Alpha      |
| Totally free (for now)         | Lacks some features |
| Robust and featureful database | Mild vendor lock-in |

### FaunaDB

  - <https://fauna.com>

| Pros                 | Cons                                          |
| -------------------- | --------------------------------------------- |
| GraphQL is powerful  | GraphQL is possibly more complex than we need |
| Powerful database    | Odd interface and usage                       |
| Seems robust? Unsure |                                               |
| No vendor lock-in    |                                               |

### Hasura

  - <https://hasura.io/>

| Pros                               | Cons                                          |
| ---------------------------------- | --------------------------------------------- |
| Open source                        | No support                                    |
| GraphQL is powerful                | GraphQL is possibly more complex than we need |
| Self-hosting gives us control      | Self-hosting is possibly difficult            |
| No vendor lock-in                  |                                               |
| Robust and featureful database     |                                               |
| Plays well with other technologies |                                               |

### Other Options

  - CouchDB / PouchDB
  - CockroachDB

And more\!
