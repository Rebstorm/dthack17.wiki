To use it:

`echo "deb http://download.opensuse.org/repositories/home:/antonbatenev:/tox/xUbuntu_$(lsb_release -rs)/ /" | sudo tee /etc/apt/sources.list.d/qtox.list `

`wget -qO - http://download.opensuse.org/repositories/home:antonbatenev:tox/xUbuntu_$(lsb_release -rs)/Release.key | sudo apt-key add - `

`sudo apt-get install qtox `

Frankenstein91 -- 431A4432B35F55CAE4DDB6502AC98F4ADEC1DEF71AB3834CE5351F6011E0DC4EC002AD08D58B