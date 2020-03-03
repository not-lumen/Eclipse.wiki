# ⭐️ Features
## **Misc** 
### Anti Flash
**Q: How does it work?**  
**A:** It removes the flash effect after X seconds or instantly. [https://i.gyazo.com/d6634d83289ab53e8d7ca10d0ca797c2.mp4](https://i.gyazo.com/d6634d83289ab53e8d7ca10d0ca797c2.mp4)

![Image of Misc tab with Anti Flash enabled](https://i.gyazo.com/41862cdd2996c0dc8d2c92133033224c.png)
![Image of Delay Anti Flash at 380 ms](https://i.gyazo.com/dab60dc1ec8cb4eaf1c627a98c49ba8f.png)

**Q: Whats the code?**  
**A:**  
```csharp 
aLocalPlayer = BClient + Offsets.dwLocalPlayer;
LocalPlayer = vam.ReadInt32((IntPtr)aLocalPlayer);
int flashDur = 0;
flashDur = vam.ReadInt32((IntPtr)LocalPlayer + Offsets.m_flFlashDuration);
if (flashDur != 0){
    Thread.Sleep(antiFlashScroll.Value);
    vam.WriteInt32((IntPtr)LocalPlayer + Offsets.m_flFlashDuration, 0);
}
```
### Bunnyhop
**Q: How does it work?**  
**A:** You can always land those bunny jumps making for character go real fast. [https://i.gyazo.com/6853a752b04cf7d5d38f7951e3591dde.mp4](https://i.gyazo.com/6853a752b04cf7d5d38f7951e3591dde.mp4)

![Image of Bunny hop active in Misc tab](https://i.gyazo.com/aaf2057c42b0868619017f4f7a6eae5e.png)

**Q: Whats the code?**  
**A:**  
```csharp
aLocalPlayer = BClient + Offsets.dwLocalPlayer;
LocalPlayer = vam.ReadInt32((IntPtr)aLocalPlayer);
fJump = BClient + Offsets.dwForceJump;
aFlags = LocalPlayer + Offsets.m_fFlags;

while (GetAsyncKeyState(32) > 0)
{
    int flags = vam.ReadInt32((IntPtr)aFlags);
    if (flags == 257)
    {
        vam.WriteInt32((IntPtr)fJump, 5);
        Thread.Sleep(10);
        vam.WriteInt32((IntPtr)fJump, 4);
    }
}
```

### Skin Changer


### Thirdperson

### Fov

## **Aim**
### Triggerbot

## **Visual**
### Glow
### Radar