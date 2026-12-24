
# Mango Wm dot files

<b><h3>SCREENSHOT PREVIEW</h3></b>
<img width="1820" height="1023" alt="Preview" src="https://github.com/user-attachments/assets/26ffe7b4-7f02-4799-b8c7-f4819aba5f11" />

<h1>From Mr Goose</h1>
<p>just some personal dot files to make my linux setup to be made from scratch easier , hope it doesnt become a os like that one DHH made.<br>
<BR>
<h5><b>DISCLAMER</b>: this was built for one purpose only , beING my gui interface for any of my linux setup</p></h5>
<br>

<h1>Packages</h1>

-sddm (use SilentSDDM by @uiriansan as the sddm lockscreen and edit to your liking )<br>
-Cava <br>
-Fastfetch <br>
-Mangowm  <br>
-Nautilus<br>
-kitty<br>
-nvim <br>
-rofi<br>
-rofi-bluetooth<br>
-swaybg<br>
-fuzzle<br>
-flameshot<br>
-fuzzle<br>
-btop<br>
-Networkmanager-dmenu<br>
<br>

<p><b>Optional packages:</b><br>
-Helium browser<br>
-metrolist.<br>
</p>
<br>
copy it directly to the ~/.config , make sure to back up your previous config <br>
<br>

<h1>Installation on arch:</h1>
<b>for every packages</b>

```
sudo pacman -S sddm cava fastfetch mangowm nautilus kitty nvim rofi swaybg fuzzel flameshot fish btop
yay -S rofi-bluetooth-git networkmanager-dmenu metrolist-desktop-bin helium-broswer-bin
```

<b>Required packages</b>
```
sudo pacman -S sddm cava fastfetch mangowm nautilus kitty nvim rofi swaybg fuzzel flameshot fish btop
yay -S rofi-bluetooth-git networkmanager-dmenu
```

<i>before installatioin make sure you have installed the yay package manager:</i><br>

```
sudo pacman -S --needed git base-devel && git clone https://aur.archlinux.org/yay.git && cd yay && makepkg -si
```

<br>
<h1>Additional Tinkering</h1>
<p>used this sddm https://github.com/uiriansan/SilentSDDM </p><br>
<p>used Networkmanager-dmenu to manage networks : https://github.com/firecat53/networkmanager-dmenu</p><br>
<b><h1>NOTE</h1></b>
<p>no notes </p>

<i><b><h4>also make sure to read the iportant thingi on folder sddm_theme_thingi</h4></b></i>
<b><h1>KEYBINDINGS</h1></b>
kitty- <b>SUPER + Return </b> <br>
fuzzle - <b> SUPER + SPACE </b> <br>
All the keybindings are editable on <b><i> <br> {dotfiles}/mango/config.conf</i> </b>



