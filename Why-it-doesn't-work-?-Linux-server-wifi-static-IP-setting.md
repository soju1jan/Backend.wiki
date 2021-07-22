01-network-manager-all.yaml

# Let NetworkManager manage all devices on this system
network:
  wifis:
    wlx1cbfce732d2e:
      addresses: [172.30.1.31/24]
      gateway4: 172.30.1.254
      nameservers:
        addresses: [168.126.63.1,8.8.8.8]
      dhcp4: no
      access-points:
              "BSnTech2":
                   password: "BlahBlahBlah...."
  version: 2
  renderer: NetworkManager

왜 안될까 ? 일단 DHCP로 받는 IP가 static하게 잡히니 그냥 사용해보면서 해결하자 ...

