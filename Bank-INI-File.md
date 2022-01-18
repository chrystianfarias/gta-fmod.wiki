## EngineBanks Section
Here you set the FMOD Audio Bank by the Vehicle Engine ID.

Example:
`Bank8 = ks_nissan_gtr`

The **Bank8** is Elegy engine bank id and is indicating a file located in `modloader\GTAFmod\banks\ks_nissan_gtr.bank`

The **Default** is default FMOD Audio Bank File.

## CarBanks Section
Here you set the FMOD Audio Bank by the Vehicle Model ID.

Example:
`Id559 = ks_toyota_supra_mkiv`

The **Id559** is Jester model id and is indicating a file located in `modloader\GTAFmod\banks\ks_toyota_supra_mkiv.bank`

## INI Example
```INI
[EngineBanks]
Default = ks_toyota_ae86
Bank8 = ks_nissan_gtr
[CarBanks]
Id559 = ks_toyota_supra_mkiv
```