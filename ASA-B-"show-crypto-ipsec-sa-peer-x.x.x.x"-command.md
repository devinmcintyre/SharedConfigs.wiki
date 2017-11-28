`peer address: ---ASA A public IP---
    Crypto map tag: outside_map0, seq num: 1, local addr: ---ASA B public IP---

      access-list outside_1_cryptomap extended permit ip 172.30.88.0 255.255.255.0 172.30.80.0 255.255.248.0
      local ident (addr/mask/prot/port): (172.30.88.0/255.255.255.0/0/0)
      remote ident (addr/mask/prot/port): (NET-LEX-Voice/255.255.248.0/0/0)
      current_peer: ---ASA A public IP---


      #pkts encaps: 30470, #pkts encrypt: 30470, #pkts digest: 30470
      #pkts decaps: 29960, #pkts decrypt: 29960, #pkts verify: 29960
      #pkts compressed: 0, #pkts decompressed: 0
      #pkts not compressed: 30470, #pkts comp failed: 0, #pkts decomp failed: 0
      #pre-frag successes: 0, #pre-frag failures: 0, #fragments created: 0
      #PMTUs sent: 0, #PMTUs rcvd: 0, #decapsulated frgs needing reassembly: 0
      #TFC rcvd: 0, #TFC sent: 0
      #Valid ICMP Errors rcvd: 0, #Invalid ICMP Errors rcvd: 0
      #send errors: 0, #recv errors: 0

      local crypto endpt.: ---ASA B public IP---/500, remote crypto endpt.: ---ASA A public IP---/500
      path mtu 1500, ipsec overhead 74(44), media mtu 1500
      PMTU time remaining (sec): 0, DF policy: copy-df
      ICMP error validation: disabled, TFC packets: disabled
      current outbound spi: 9CB991F4
      current inbound spi : 963F87BC

    inbound esp sas:
      spi: 0x963F87BC (2520745916)
         transform: esp-aes-256 esp-sha-hmac no compression
         in use settings ={L2L, Tunnel, PFS Group 2, IKEv2, }
         slot: 0, conn_id: 36864, crypto-map: outside_map0
         sa timing: remaining key lifetime (kB/sec): (4144555/15914)
         IV size: 16 bytes
         replay detection support: Y
         Anti replay bitmap:
          0xFFFFFFFF 0xFFFFFFFF
    outbound esp sas:
      spi: 0x9CB991F4 (2629407220)
         transform: esp-aes-256 esp-sha-hmac no compression
         in use settings ={L2L, Tunnel, PFS Group 2, IKEv2, }
         slot: 0, conn_id: 36864, crypto-map: outside_map0
         sa timing: remaining key lifetime (kB/sec): (4189519/15914)
         IV size: 16 bytes
         replay detection support: Y
         Anti replay bitmap:
          0x00000000 0x00000001

    Crypto map tag: outside_map0, seq num: 1, local addr: ---ASA B public IP---

      access-list outside_1_cryptomap extended permit ip 172.30.88.0 255.255.255.0 172.30.36.0 255.255.252.0
      local ident (addr/mask/prot/port): (172.30.88.0/255.255.255.0/0/0)
      remote ident (addr/mask/prot/port): (NET-LEX-CO/255.255.252.0/0/0)
      current_peer: ---ASA A public IP---


      #pkts encaps: 19957, #pkts encrypt: 19957, #pkts digest: 19957
      #pkts decaps: 19957, #pkts decrypt: 19957, #pkts verify: 19957
      #pkts compressed: 0, #pkts decompressed: 0
      #pkts not compressed: 19957, #pkts comp failed: 0, #pkts decomp failed: 0
      #pre-frag successes: 0, #pre-frag failures: 0, #fragments created: 0
      #PMTUs sent: 0, #PMTUs rcvd: 0, #decapsulated frgs needing reassembly: 0
      #TFC rcvd: 0, #TFC sent: 0
      #Valid ICMP Errors rcvd: 0, #Invalid ICMP Errors rcvd: 0
      #send errors: 0, #recv errors: 0

      local crypto endpt.: ---ASA B public IP---/500, remote crypto endpt.: ---ASA A public IP---/500
      path mtu 1500, ipsec overhead 74(44), media mtu 1500
      PMTU time remaining (sec): 0, DF policy: copy-df
      ICMP error validation: disabled, TFC packets: disabled
      current outbound spi: 894702C7
      current inbound spi : 076D7C0C

    inbound esp sas:
      spi: 0x076D7C0C (124615692)
         transform: esp-aes-256 esp-sha-hmac no compression
         in use settings ={L2L, Tunnel, PFS Group 2, IKEv2, }
         slot: 0, conn_id: 36864, crypto-map: outside_map0
         sa timing: remaining key lifetime (kB/sec): (4191940/15610)
         IV size: 16 bytes
         replay detection support: Y
         Anti replay bitmap:
          0xFFFFFFFF 0xFFFFFFFF
    outbound esp sas:
      spi: 0x894702C7 (2303132359)
         transform: esp-aes-256 esp-sha-hmac no compression
         in use settings ={L2L, Tunnel, PFS Group 2, IKEv2, }
         slot: 0, conn_id: 36864, crypto-map: outside_map0
         sa timing: remaining key lifetime (kB/sec): (4330180/15610)
         IV size: 16 bytes
         replay detection support: Y
         Anti replay bitmap:
          0x00000000 0x00000001

    Crypto map tag: outside_map0, seq num: 1, local addr: ---ASA B public IP---

      access-list outside_1_cryptomap extended permit ip 192.168.0.0 255.255.255.0 172.30.36.0 255.255.252.0
      local ident (addr/mask/prot/port): (192.168.0.0/255.255.255.0/0/0)
      remote ident (addr/mask/prot/port): (NET-LEX-CO/255.255.252.0/0/0)
      current_peer: ---ASA A public IP---


      #pkts encaps: 16676, #pkts encrypt: 16676, #pkts digest: 16676
      #pkts decaps: 0, #pkts decrypt: 0, #pkts verify: 0
      #pkts compressed: 0, #pkts decompressed: 0
      #pkts not compressed: 16676, #pkts comp failed: 0, #pkts decomp failed: 0
      #pre-frag successes: 0, #pre-frag failures: 0, #fragments created: 0
      #PMTUs sent: 0, #PMTUs rcvd: 0, #decapsulated frgs needing reassembly: 0
      #TFC rcvd: 0, #TFC sent: 0
      #Valid ICMP Errors rcvd: 0, #Invalid ICMP Errors rcvd: 0
      #send errors: 0, #recv errors: 0

      local crypto endpt.: ---ASA B public IP---/500, remote crypto endpt.: ---ASA A public IP---/500
      path mtu 1500, ipsec overhead 74(44), media mtu 1500
      PMTU time remaining (sec): 0, DF policy: copy-df
      ICMP error validation: disabled, TFC packets: disabled
      current outbound spi: 18010FC0
      current inbound spi : 71E90529

    inbound esp sas:
      spi: 0x71E90529 (1911096617)
         transform: esp-aes-256 esp-sha-hmac no compression
         in use settings ={L2L, Tunnel, PFS Group 2, IKEv2, }
         slot: 0, conn_id: 36864, crypto-map: outside_map0
         sa timing: remaining key lifetime (kB/sec): (4285440/5098)
         IV size: 16 bytes
         replay detection support: Y
         Anti replay bitmap:
          0x00000000 0x00000001
    outbound esp sas:
      spi: 0x18010FC0 (402722752)
         transform: esp-aes-256 esp-sha-hmac no compression
         in use settings ={L2L, Tunnel, PFS Group 2, IKEv2, }
         slot: 0, conn_id: 36864, crypto-map: outside_map0
         sa timing: remaining key lifetime (kB/sec): (4054029/5098)
         IV size: 16 bytes
         replay detection support: Y
         Anti replay bitmap:
          0x00000000 0x00000001

    Crypto map tag: outside_map0, seq num: 1, local addr: ---ASA B public IP---

      access-list outside_1_cryptomap extended permit ip 192.168.0.0 255.255.255.0 172.30.52.0 255.255.252.0
      local ident (addr/mask/prot/port): (192.168.0.0/255.255.255.0/0/0)
      remote ident (addr/mask/prot/port): (NET-LEX-District/255.255.252.0/0/0)
      current_peer: ---ASA A public IP---


      #pkts encaps: 23914, #pkts encrypt: 23914, #pkts digest: 23914
      #pkts decaps: 0, #pkts decrypt: 0, #pkts verify: 0
      #pkts compressed: 0, #pkts decompressed: 0
      #pkts not compressed: 23914, #pkts comp failed: 0, #pkts decomp failed: 0
      #pre-frag successes: 0, #pre-frag failures: 0, #fragments created: 0
      #PMTUs sent: 0, #PMTUs rcvd: 0, #decapsulated frgs needing reassembly: 0
      #TFC rcvd: 0, #TFC sent: 0
      #Valid ICMP Errors rcvd: 0, #Invalid ICMP Errors rcvd: 0
      #send errors: 0, #recv errors: 0

      local crypto endpt.: ---ASA B public IP---/500, remote crypto endpt.: ---ASA A public IP---/500
      path mtu 1500, ipsec overhead 74(44), media mtu 1500
      PMTU time remaining (sec): 0, DF policy: copy-df
      ICMP error validation: disabled, TFC packets: disabled
      current outbound spi: F001223F
      current inbound spi : 84F990CB

    inbound esp sas:
      spi: 0x84F990CB (2230948043)
         transform: esp-aes-256 esp-sha-hmac no compression
         in use settings ={L2L, Tunnel, PFS Group 2, IKEv2, }
         slot: 0, conn_id: 36864, crypto-map: outside_map0
         sa timing: remaining key lifetime (kB/sec): (4055040/5105)
         IV size: 16 bytes
         replay detection support: Y
         Anti replay bitmap:
          0x00000000 0x00000001
    outbound esp sas:
      spi: 0xF001223F (4026606143)
         transform: esp-aes-256 esp-sha-hmac no compression
         in use settings ={L2L, Tunnel, PFS Group 2, IKEv2, }
         slot: 0, conn_id: 36864, crypto-map: outside_map0
         sa timing: remaining key lifetime (kB/sec): (4099700/5105)
         IV size: 16 bytes
         replay detection support: Y
         Anti replay bitmap:
          0x00000000 0x00000001

    Crypto map tag: outside_map0, seq num: 1, local addr: ---ASA B public IP---

      access-list outside_1_cryptomap extended permit ip 192.168.0.0 255.255.255.0 172.30.0.0 255.255.248.0
      local ident (addr/mask/prot/port): (192.168.0.0/255.255.255.0/0/0)
      remote ident (addr/mask/prot/port): (NET-LEX-HS/255.255.248.0/0/0)
      current_peer: ---ASA A public IP---


      #pkts encaps: 8703, #pkts encrypt: 8703, #pkts digest: 8703
      #pkts decaps: 0, #pkts decrypt: 0, #pkts verify: 0
      #pkts compressed: 0, #pkts decompressed: 0
      #pkts not compressed: 8703, #pkts comp failed: 0, #pkts decomp failed: 0
      #pre-frag successes: 0, #pre-frag failures: 0, #fragments created: 0
      #PMTUs sent: 0, #PMTUs rcvd: 0, #decapsulated frgs needing reassembly: 0
      #TFC rcvd: 0, #TFC sent: 0
      #Valid ICMP Errors rcvd: 0, #Invalid ICMP Errors rcvd: 0
      #send errors: 0, #recv errors: 0

      local crypto endpt.: ---ASA B public IP---/500, remote crypto endpt.: ---ASA A public IP---/500
      path mtu 1500, ipsec overhead 74(44), media mtu 1500
      PMTU time remaining (sec): 0, DF policy: copy-df
      ICMP error validation: disabled, TFC packets: disabled
      current outbound spi: D7D7FCC7
      current inbound spi : AC60D4E1

    inbound esp sas:
      spi: 0xAC60D4E1 (2892027105)
         transform: esp-aes-256 esp-sha-hmac no compression
         in use settings ={L2L, Tunnel, PFS Group 2, IKEv2, }
         slot: 0, conn_id: 36864, crypto-map: outside_map0
         sa timing: remaining key lifetime (kB/sec): (4285440/5081)
         IV size: 16 bytes
         replay detection support: Y
         Anti replay bitmap:
          0x00000000 0x00000001
    outbound esp sas:
      spi: 0xD7D7FCC7 (3621256391)
         transform: esp-aes-256 esp-sha-hmac no compression
         in use settings ={L2L, Tunnel, PFS Group 2, IKEv2, }
         slot: 0, conn_id: 36864, crypto-map: outside_map0
         sa timing: remaining key lifetime (kB/sec): (4330988/5081)
         IV size: 16 bytes
         replay detection support: Y
         Anti replay bitmap:
          0x00000000 0x00000001

    Crypto map tag: outside_map0, seq num: 1, local addr: ---ASA B public IP---

      access-list outside_1_cryptomap extended permit ip 192.168.0.0 255.255.255.0 172.30.80.0 255.255.248.0
      local ident (addr/mask/prot/port): (192.168.0.0/255.255.255.0/0/0)
      remote ident (addr/mask/prot/port): (NET-LEX-Voice/255.255.248.0/0/0)
      current_peer: ---ASA A public IP---


      #pkts encaps: 16031, #pkts encrypt: 16031, #pkts digest: 16031
      #pkts decaps: 16031, #pkts decrypt: 16031, #pkts verify: 16031
      #pkts compressed: 0, #pkts decompressed: 0
      #pkts not compressed: 16031, #pkts comp failed: 0, #pkts decomp failed: 0
      #pre-frag successes: 0, #pre-frag failures: 0, #fragments created: 0
      #PMTUs sent: 0, #PMTUs rcvd: 0, #decapsulated frgs needing reassembly: 0
      #TFC rcvd: 0, #TFC sent: 0
      #Valid ICMP Errors rcvd: 0, #Invalid ICMP Errors rcvd: 0
      #send errors: 0, #recv errors: 0

      local crypto endpt.: ---ASA B public IP---/500, remote crypto endpt.: ---ASA A public IP---/500
      path mtu 1500, ipsec overhead 74(44), media mtu 1500
      PMTU time remaining (sec): 0, DF policy: copy-df
      ICMP error validation: disabled, TFC packets: disabled
      current outbound spi: 390F903D
      current inbound spi : D2941342

    inbound esp sas:
      spi: 0xD2941342 (3532919618)
         transform: esp-aes-256 esp-sha-hmac no compression
         in use settings ={L2L, Tunnel, PFS Group 2, IKEv2, }
         slot: 0, conn_id: 36864, crypto-map: outside_map0
         sa timing: remaining key lifetime (kB/sec): (4100180/12636)
         IV size: 16 bytes
         replay detection support: Y
         Anti replay bitmap:
          0xFFFFFFFF 0xFFFFFFFF
    outbound esp sas:
      spi: 0x390F903D (957321277)
         transform: esp-aes-256 esp-sha-hmac no compression
         in use settings ={L2L, Tunnel, PFS Group 2, IKEv2, }
         slot: 0, conn_id: 36864, crypto-map: outside_map0
         sa timing: remaining key lifetime (kB/sec): (3961940/12636)
         IV size: 16 bytes
         replay detection support: Y
         Anti replay bitmap:
          0x00000000 0x00000001`