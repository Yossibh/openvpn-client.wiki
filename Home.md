Welcome to the openvpn-client wiki!

sudo docker run --cap-add=NET_ADMIN --device /dev/net/tun --name openvpn-client             -v /var/tmp/vpn:/vpn -d openvpn-client             -v "108.244.166.207;yb831g;Aa123456"

docker build -t openvpn-client .