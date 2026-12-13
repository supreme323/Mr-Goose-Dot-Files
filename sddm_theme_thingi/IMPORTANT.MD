THIS IS IMPORTANT NOTE

while adding themes to your /usr/share/sddm dont froget to 
go to terminal and run this command 
~ cd /usr/share/sddm/themes/background
~ ln -s ~/.config/wallpaper ~

this makes sures that any wallpaper added on ~/.config/wallpaper is readable to sddm

also to change the wallpaper on sddm go to sdd/themes/configs/default.conf and replace something.png with any wallpaper on ~/.config/wallpaper
