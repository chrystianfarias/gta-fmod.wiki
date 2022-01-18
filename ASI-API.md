## Exported Functions

```cpp
float GetCurrentRPM();
```
Get current vehicle RPM
```cpp
int GetCurrentGear();
```
Get current vehicle Gear
```cpp
void SetCurrentGear(int gear);
```
Set current vehicle Gear
```cpp
float GetClutchValue();
```
Get current clutch value (0.0 - 1.0)
```cpp
void SetClutchValue(float clutch);
```
Set current clutch value (0.0 - 1.0)
```cpp
void SetVehicleFMODBank(CVehicle* vehicle, char* bank, char* absolutePath);
```
Set Vehicle instance FMOD Bank
```cpp
void SetModelIdFMODBank(int id, char* bank, char* absolutePath);
```
Set Model ID FMOD Bank
```cpp
void SetEngineSoundIdFMODBank(int id, char* bank, char* absolutePath);
```
Set Engine Sound ID FMOD Bank

## How to use
See [GTAFmodDashBoard.cpp example](https://github.com/chrystianfarias/gta-fmod/blob/main/GTAFmodDashboard/GTAFmodDashboard.cpp).

Declare external function:
```cpp
typedef float (__cdecl* GTAFmod_Ext_GetCurrentRPM)();
GTAFmod_Ext_GetCurrentRPM gtaFmod_Ext_GetCurrentRPM;

typedef void(__cdecl* GTAFmod_Ext_SetVehicleFMODBank)(CVehicle* vehicle, char* bank, char* absolutePath);
GTAFmod_Ext_SetVehicleFMODBank gtaFmod_Ext_SetVehicleFMODBank;
```
Load GTAFmod module instance (in script start)
```cpp
HINSTANCE moduleGTAFmod = GetModuleHandleA("GTAFmod.SA.asi");
if (moduleGTAFmod) {
    gtaFmod_Ext_GetCurrentRPM = (GTAFmod_Ext_GetCurrentRPM)GetProcAddress(moduleGTAFmod, "Ext_GetCurrentRPM");
    gtaFmod_Ext_SetVehicleFMODBank = (GTAFmod_Ext_SetVehicleFMODBank)GetProcAddress(moduleGTAFmod, "Ext_SetVehicleFMODBank");
}
else {
    moduleGTAFmod = 0;
    gtaFmod_Ext_GetCurrentRPM = 0;
    gtaFmod_Ext_SetVehicleFMODBank = 0;
}
```
Use Function
```cpp
gtaFmod_Ext_SetVehicleFMODBank(vehicle, (char*)"ks_mazda_rx7_spirit_r", GAME_PATH((char*)"modloader\\GTAFmod\\banks\\ks_mazda_rx7_spirit_r.bank"));
```
**vehicle** is CVehicle instance