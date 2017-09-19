To use it:

`echo "deb http://download.opensuse.org/repositories/home:/antonbatenev:/tox/xUbuntu_$(lsb_release -rs)/ /" | sudo tee /etc/apt/sources.list.d/qtox.list `

`wget -qO - http://download.opensuse.org/repositories/home:antonbatenev:tox/xUbuntu_$(lsb_release -rs)/Release.key | sudo apt-key add - `

`sudo apt-get install qtox `

Frankenstein91 -- 81BFD49D37AD31D6296B915710CF178E0679AB96028E07069BC23EA47C4B6A78CD3C183A2210