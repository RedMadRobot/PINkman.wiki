# Using blacklists

This library has an inner blacklist of the most frequently PINs
```kotlin
val DEFAULT_BLACKLIST = listOf(
    "1234", // Freq: 10.713%
    "1111", // Freq: 6.016%
    "0000", // Freq: 1.881%
    "1212" // Freq: 1.197%
)
```
And you can use it as follows:

```kotlin
val pinkman = Pinkman(applicationContext, pinBlacklist = Pinkman.DEFAULT_BLACKLIST)

try {
    pinkman.createPin("0000")
} catch(e: BlacklistedPinException) {
    shameTheUser()
}
```

Sometimes, you may need to expand or even replace this list with your own.

```kotlin
val pinkman = Pinkman(applicationContext, pinBlacklist = Pinkman.DEFAULT_BLACKLIST + listOf("8557", "2392", "6930"))
```
```kotlin
val pinkman = Pinkman(applicationContext, pinBlacklist = listOf("8557", "2392", "6930"))
```

# Using coroutines
TBD

# Using RxJava
TBD