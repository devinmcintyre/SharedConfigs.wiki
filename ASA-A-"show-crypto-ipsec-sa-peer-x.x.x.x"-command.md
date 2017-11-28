`
    peer address: ---ASA B public IP---
    Crypto map tag: NebraskaLink_map, seq num: 1, local addr: ---ASA A public IP---

      access-list NebraskaLink_cryptomap extended permit ip 172.30.0.0 255.255.248.0 192.168.0.0 255.255.255.0
      local ident (addr/mask/prot/port): (172.30.0.0/255.255.248.0/0/0)
      remote ident (addr/mask/prot/port): (192.168.0.0/255.255.255.0/0/0)
      current_peer: ---ASA B public IP---

      #pkts encaps: 0, #pkts encrypt: 0, #pkts digest: 0
      #pkts decaps: 8695, #pkts decrypt: 8695, #pkts verify: 8695
      #pkts compressed: 0, #pkts decompressed: 0
      #pkts not compressed: 0, #pkts comp failed: 0, #pkts decomp failed: 0
      #pre-frag successes: 0, #pre-frag failures: 0, #fragments created: 0
      #PMTUs sent: 0, #PMTUs rcvd: 0, #decapsulated frgs needing reassembly: 0
      #TFC rcvd: 0, #TFC sent: 0
      #Valid ICMP Errors rcvd: 0, #Invalid ICMP Errors rcvd: 0
      #send errors: 0, #recv errors: 0

      local crypto endpt.: ---ASA A public IP---/500, remote crypto endpt.: ---ASA B public IP---/500
      path mtu 1500, ipsec overhead 74(44), media mtu 1500
      PMTU time remaining (sec): 0, DF policy: copy-df
      ICMP error validation: disabled, TFC packets: disabled
      current outbound spi: AC60D4E1
      current inbound spi : D7D7FCC7

    inbound esp sas:
      spi: 0xD7D7FCC7 (3621256391)
         transform: esp-aes-256 esp-sha-hmac no compression
         in use settings ={L2L, Tunnel, PFS Group 2, IKEv2, }
         slot: 0, conn_id: 62328832, crypto-map: NebraskaLink_map
         sa timing: remaining key lifetime (kB/sec): (4054508/5164)
         IV size: 16 bytes
         replay detection support: Y
         Anti replay bitmap:
          0xFFFFFFFF 0xFFFFFFFF
    outbound esp sas:
      spi: 0xAC60D4E1 (2892027105)
         transform: esp-aes-256 esp-sha-hmac no compression
         in use settings ={L2L, Tunnel, PFS Group 2, IKEv2, }
         slot: 0, conn_id: 62328832, crypto-map: NebraskaLink_map
         sa timing: remaining key lifetime (kB/sec): (4101120/5164)
         IV size: 16 bytes
         replay detection support: Y
         Anti replay bitmap:
          0x00000000 0x00000001

    Crypto map tag: NebraskaLink_map, seq num: 1, local addr: ---ASA A public IP---

      access-list NebraskaLink_cryptomap extended permit ip 172.30.36.0 255.255.252.0 172.30.88.0 255.255.255.0
      local ident (addr/mask/prot/port): (172.30.36.0/255.255.252.0/0/0)
      remote ident (addr/mask/prot/port): (172.30.88.0/255.255.255.0/0/0)
      current_peer: ---ASA B public IP---

      #pkts encaps: 19884, #pkts encrypt: 19884, #pkts digest: 19884
      #pkts decaps: 19863, #pkts decrypt: 19863, #pkts verify: 19863
      #pkts compressed: 0, #pkts decompressed: 0
      #pkts not compressed: 19884, #pkts comp failed: 0, #pkts decomp failed: 0
      #pre-frag successes: 0, #pre-frag failures: 0, #fragments created: 0
      #PMTUs sent: 0, #PMTUs rcvd: 0, #decapsulated frgs needing reassembly: 0
      #TFC rcvd: 0, #TFC sent: 0
      #Valid ICMP Errors rcvd: 0, #Invalid ICMP Errors rcvd: 0
      #send errors: 0, #recv errors: 0

      local crypto endpt.: ---ASA A public IP---/500, remote crypto endpt.: ---ASA B public IP---/500
      path mtu 1500, ipsec overhead 74(44), media mtu 1500
      PMTU time remaining (sec): 0, DF policy: copy-df
      ICMP error validation: disabled, TFC packets: disabled
      current outbound spi: 076D7C0C
      current inbound spi : 894702C7

    inbound esp sas:
      spi: 0x894702C7 (2303132359)
         transform: esp-aes-256 esp-sha-hmac no compression
         in use settings ={L2L, Tunnel, PFS Group 2, IKEv2, }
         slot: 0, conn_id: 62328832, crypto-map: NebraskaLink_map
         sa timing: remaining key lifetime (kB/sec): (4145865/15691)
         IV size: 16 bytes
         replay detection support: Y
         Anti replay bitmap:
          0xFFFFFFFF 0xFFFFFFFF
    outbound esp sas:
      spi: 0x076D7C0C (124615692)
         transform: esp-aes-256 esp-sha-hmac no compression
         in use settings ={L2L, Tunnel, PFS Group 2, IKEv2, }
         slot: 0, conn_id: 62328832, crypto-map: NebraskaLink_map
         sa timing: remaining key lifetime (kB/sec): (4099784/15691)
         IV size: 16 bytes
         replay detection support: Y
         Anti replay bitmap:
          0x00000000 0x00000001

    Crypto map tag: NebraskaLink_map, seq num: 1, local addr: ---ASA A public IP---

      access-list NebraskaLink_cryptomap extended permit ip 172.30.36.0 255.255.252.0 192.168.0.0 255.255.255.0
      local ident (addr/mask/prot/port): (172.30.36.0/255.255.252.0/0/0)
      remote ident (addr/mask/prot/port): (192.168.0.0/255.255.255.0/0/0)
      current_peer: ---ASA B public IP---

      #pkts encaps: 0, #pkts encrypt: 0, #pkts digest: 0
      #pkts decaps: 16664, #pkts decrypt: 16664, #pkts verify: 16664
      #pkts compressed: 0, #pkts decompressed: 0
      #pkts not compressed: 0, #pkts comp failed: 0, #pkts decomp failed: 0
      #pre-frag successes: 0, #pre-frag failures: 0, #fragments created: 0
      #PMTUs sent: 0, #PMTUs rcvd: 0, #decapsulated frgs needing reassembly: 0
      #TFC rcvd: 0, #TFC sent: 0
      #Valid ICMP Errors rcvd: 0, #Invalid ICMP Errors rcvd: 0
      #send errors: 0, #recv errors: 0

      local crypto endpt.: ---ASA A public IP---/500, remote crypto endpt.: ---ASA B public IP---/500
      path mtu 1500, ipsec overhead 74(44), media mtu 1500
      PMTU time remaining (sec): 0, DF policy: copy-df
      ICMP error validation: disabled, TFC packets: disabled
      current outbound spi: 71E90529
      current inbound spi : 18010FC0

    inbound esp sas:
      spi: 0x18010FC0 (402722752)
         transform: esp-aes-256 esp-sha-hmac no compression
         in use settings ={L2L, Tunnel, PFS Group 2, IKEv2, }
         slot: 0, conn_id: 62328832, crypto-map: NebraskaLink_map
         sa timing: remaining key lifetime (kB/sec): (4238350/5181)
         IV size: 16 bytes
         replay detection support: Y
         Anti replay bitmap:
          0xFFFFFFFF 0xFFFFFFFF
    outbound esp sas:
      spi: 0x71E90529 (1911096617)
         transform: esp-aes-256 esp-sha-hmac no compression
         in use settings ={L2L, Tunnel, PFS Group 2, IKEv2, }
         slot: 0, conn_id: 62328832, crypto-map: NebraskaLink_map
         sa timing: remaining key lifetime (kB/sec): (4101120/5181)
         IV size: 16 bytes
         replay detection support: Y
         Anti replay bitmap:
          0x00000000 0x00000001

    Crypto map tag: NebraskaLink_map, seq num: 1, local addr: ---ASA A public IP---

      access-list NebraskaLink_cryptomap extended permit ip 172.30.52.0 255.255.252.0 192.168.0.0 255.255.255.0
      local ident (addr/mask/prot/port): (172.30.52.0/255.255.252.0/0/0)
      remote ident (addr/mask/prot/port): (192.168.0.0/255.255.255.0/0/0)
      current_peer: ---ASA B public IP---

      #pkts encaps: 0, #pkts encrypt: 0, #pkts digest: 0
      #pkts decaps: 23872, #pkts decrypt: 23872, #pkts verify: 23872
      #pkts compressed: 0, #pkts decompressed: 0
      #pkts not compressed: 0, #pkts comp failed: 0, #pkts decomp failed: 0
      #pre-frag successes: 0, #pre-frag failures: 0, #fragments created: 0
      #PMTUs sent: 0, #PMTUs rcvd: 0, #decapsulated frgs needing reassembly: 0
      #TFC rcvd: 0, #TFC sent: 0
      #Valid ICMP Errors rcvd: 0, #Invalid ICMP Errors rcvd: 0
      #send errors: 0, #recv errors: 0

      local crypto endpt.: ---ASA A public IP---/500, remote crypto endpt.: ---ASA B public IP---/500
      path mtu 1500, ipsec overhead 74(44), media mtu 1500
      PMTU time remaining (sec): 0, DF policy: copy-df
      ICMP error validation: disabled, TFC packets: disabled
      current outbound spi: 84F990CB
      current inbound spi : F001223F

    inbound esp sas:
      spi: 0xF001223F (4026606143)
         transform: esp-aes-256 esp-sha-hmac no compression
         in use settings ={L2L, Tunnel, PFS Group 2, IKEv2, }
         slot: 0, conn_id: 62328832, crypto-map: NebraskaLink_map
         sa timing: remaining key lifetime (kB/sec): (4330102/5188)
         IV size: 16 bytes
         replay detection support: Y
         Anti replay bitmap:
          0xFFFFFFFF 0xFFFFFFFF
    outbound esp sas:
      spi: 0x84F990CB (2230948043)
         transform: esp-aes-256 esp-sha-hmac no compression
         in use settings ={L2L, Tunnel, PFS Group 2, IKEv2, }
         slot: 0, conn_id: 62328832, crypto-map: NebraskaLink_map
         sa timing: remaining key lifetime (kB/sec): (3916800/5188)
         IV size: 16 bytes
         replay detection support: Y
         Anti replay bitmap:
          0x00000000 0x00000001

    Crypto map tag: NebraskaLink_map, seq num: 1, local addr: ---ASA A public IP---

      access-list NebraskaLink_cryptomap extended permit ip 172.30.52.0 255.255.252.0 192.168.0.0 255.255.255.0
      local ident (addr/mask/prot/port): (172.30.52.0/255.255.252.0/0/0)
      remote ident (addr/mask/prot/port): (192.168.0.0/255.255.255.0/0/0)
      current_peer: ---ASA B public IP---

      #pkts encaps: 43815, #pkts encrypt: 43815, #pkts digest: 43815
      #pkts decaps: 8, #pkts decrypt: 8, #pkts verify: 8
      #pkts compressed: 0, #pkts decompressed: 0
      #pkts not compressed: 43815, #pkts comp failed: 0, #pkts decomp failed: 0
      #pre-frag successes: 0, #pre-frag failures: 0, #fragments created: 0
      #PMTUs sent: 0, #PMTUs rcvd: 0, #decapsulated frgs needing reassembly: 0
      #TFC rcvd: 0, #TFC sent: 0
      #Valid ICMP Errors rcvd: 0, #Invalid ICMP Errors rcvd: 0
      #send errors: 0, #recv errors: 0

      local crypto endpt.: ---ASA A public IP---/500, remote crypto endpt.: ---ASA B public IP---/500
      path mtu 1500, ipsec overhead 74(44), media mtu 1500
      PMTU time remaining (sec): 0, DF policy: copy-df
      ICMP error validation: disabled, TFC packets: disabled
      current outbound spi: 8C656306
      current inbound spi : 73540A95

    inbound esp sas:
      spi: 0x73540A95 (1934887573)
         transform: esp-aes-256 esp-sha-hmac no compression
         in use settings ={L2L, Tunnel, PFS Group 2, IKEv2, }
         slot: 0, conn_id: 62328832, crypto-map: NebraskaLink_map
         sa timing: remaining key lifetime (kB/sec): (4147198/5151)
         IV size: 16 bytes
         replay detection support: Y
         Anti replay bitmap:
          0x00000000 0x000001FF
    outbound esp sas:
      spi: 0x8C656306 (2355454726)
         transform: esp-aes-256 esp-sha-hmac no compression
         in use settings ={L2L, Tunnel, PFS Group 2, IKEv2, }
         slot: 0, conn_id: 62328832, crypto-map: NebraskaLink_map
         sa timing: remaining key lifetime (kB/sec): (3914157/5151)
         IV size: 16 bytes
         replay detection support: Y
         Anti replay bitmap:
          0x00000000 0x00000001

    Crypto map tag: NebraskaLink_map, seq num: 1, local addr: ---ASA A public IP---

      access-list NebraskaLink_cryptomap extended permit ip 172.30.60.0 255.255.252.0 192.168.0.0 255.255.255.0
      local ident (addr/mask/prot/port): (172.30.60.0/255.255.252.0/0/0)
      remote ident (addr/mask/prot/port): (192.168.0.0/255.255.255.0/0/0)
      current_peer: ---ASA B public IP---

      #pkts encaps: 2742, #pkts encrypt: 2742, #pkts digest: 2742
      #pkts decaps: 0, #pkts decrypt: 0, #pkts verify: 0
      #pkts compressed: 0, #pkts decompressed: 0
      #pkts not compressed: 2742, #pkts comp failed: 0, #pkts decomp failed: 0
      #pre-frag successes: 0, #pre-frag failures: 0, #fragments created: 0
      #PMTUs sent: 0, #PMTUs rcvd: 0, #decapsulated frgs needing reassembly: 0
      #TFC rcvd: 0, #TFC sent: 0
      #Valid ICMP Errors rcvd: 0, #Invalid ICMP Errors rcvd: 0
      #send errors: 0, #recv errors: 0

      local crypto endpt.: ---ASA A public IP---/500, remote crypto endpt.: ---ASA B public IP---/500
      path mtu 1500, ipsec overhead 74(44), media mtu 1500
      PMTU time remaining (sec): 0, DF policy: copy-df
      ICMP error validation: disabled, TFC packets: disabled
      current outbound spi: 066207AD
      current inbound spi : D14E58C3

    inbound esp sas:
      spi: 0xD14E58C3 (3511572675)
         transform: esp-aes-256 esp-sha-hmac no compression
         in use settings ={L2L, Tunnel, PFS Group 2, IKEv2, }
         slot: 0, conn_id: 62328832, crypto-map: NebraskaLink_map
         sa timing: remaining key lifetime (kB/sec): (3962880/5141)
         IV size: 16 bytes
         replay detection support: Y
         Anti replay bitmap:
          0x00000000 0x00000001
    outbound esp sas:
      spi: 0x066207AD (107087789)
         transform: esp-aes-256 esp-sha-hmac no compression
         in use settings ={L2L, Tunnel, PFS Group 2, IKEv2, }
         slot: 0, conn_id: 62328832, crypto-map: NebraskaLink_map
         sa timing: remaining key lifetime (kB/sec): (4193112/5141)
         IV size: 16 bytes
         replay detection support: Y
         Anti replay bitmap:
          0x00000000 0x00000001

    Crypto map tag: NebraskaLink_map, seq num: 1, local addr: ---ASA A public IP---

      access-list NebraskaLink_cryptomap extended permit ip 172.30.80.0 255.255.248.0 192.168.0.0 255.255.255.0
      local ident (addr/mask/prot/port): (172.30.80.0/255.255.248.0/0/0)
      remote ident (addr/mask/prot/port): (192.168.0.0/255.255.255.0/0/0)
      current_peer: ---ASA B public IP---

      #pkts encaps: 15959, #pkts encrypt: 15959, #pkts digest: 15959
      #pkts decaps: 15941, #pkts decrypt: 15941, #pkts verify: 15941
      #pkts compressed: 0, #pkts decompressed: 0
      #pkts not compressed: 15959, #pkts comp failed: 0, #pkts decomp failed: 0
      #pre-frag successes: 0, #pre-frag failures: 0, #fragments created: 0
      #PMTUs sent: 0, #PMTUs rcvd: 0, #decapsulated frgs needing reassembly: 0
      #TFC rcvd: 0, #TFC sent: 0
      #Valid ICMP Errors rcvd: 0, #Invalid ICMP Errors rcvd: 0
      #send errors: 0, #recv errors: 0

      local crypto endpt.: ---ASA A public IP---/500, remote crypto endpt.: ---ASA B public IP---/500
      path mtu 1500, ipsec overhead 74(44), media mtu 1500
      PMTU time remaining (sec): 0, DF policy: copy-df
      ICMP error validation: disabled, TFC packets: disabled
      current outbound spi: D2941342
      current inbound spi : 390F903D

    inbound esp sas:
      spi: 0x390F903D (957321277)
         transform: esp-aes-256 esp-sha-hmac no compression
         in use settings ={L2L, Tunnel, PFS Group 2, IKEv2, }
         slot: 0, conn_id: 62328832, crypto-map: NebraskaLink_map
         sa timing: remaining key lifetime (kB/sec): (4008025/12719)
         IV size: 16 bytes
         replay detection support: Y
         Anti replay bitmap:
          0xFFFFFFFF 0xFFFFFFFF
    outbound esp sas:
      spi: 0xD2941342 (3532919618)
         transform: esp-aes-256 esp-sha-hmac no compression
         in use settings ={L2L, Tunnel, PFS Group 2, IKEv2, }
         slot: 0, conn_id: 62328832, crypto-map: NebraskaLink_map
         sa timing: remaining key lifetime (kB/sec): (4330584/12719)
         IV size: 16 bytes
         replay detection support: Y
         Anti replay bitmap:
          0x00000000 0x00000001

    Crypto map tag: NebraskaLink_map, seq num: 1, local addr: ---ASA A public IP---

      access-list NebraskaLink_cryptomap extended permit ip 172.30.80.0 255.255.248.0 172.30.88.0 255.255.255.0
      local ident (addr/mask/prot/port): (172.30.80.0/255.255.248.0/0/0)
      remote ident (addr/mask/prot/port): (172.30.88.0/255.255.255.0/0/0)
      current_peer: ---ASA B public IP---

      #pkts encaps: 29821, #pkts encrypt: 29821, #pkts digest: 29821
      #pkts decaps: 30292, #pkts decrypt: 30292, #pkts verify: 30292
      #pkts compressed: 0, #pkts decompressed: 0
      #pkts not compressed: 29821, #pkts comp failed: 0, #pkts decomp failed: 0
      #pre-frag successes: 0, #pre-frag failures: 0, #fragments created: 0
      #PMTUs sent: 0, #PMTUs rcvd: 0, #decapsulated frgs needing reassembly: 0
      #TFC rcvd: 0, #TFC sent: 0
      #Valid ICMP Errors rcvd: 0, #Invalid ICMP Errors rcvd: 0
      #send errors: 0, #recv errors: 0

      local crypto endpt.: ---ASA A public IP---/500, remote crypto endpt.: ---ASA B public IP---/500
      path mtu 1500, ipsec overhead 74(44), media mtu 1500
      PMTU time remaining (sec): 0, DF policy: copy-df
      ICMP error validation: disabled, TFC packets: disabled
      current outbound spi: 963F87BC
      current inbound spi : 9CB991F4

    inbound esp sas:
      spi: 0x9CB991F4 (2629407220)
         transform: esp-aes-256 esp-sha-hmac no compression
         in use settings ={L2L, Tunnel, PFS Group 2, IKEv2, }
         slot: 0, conn_id: 62328832, crypto-map: NebraskaLink_map
         sa timing: remaining key lifetime (kB/sec): (4281694/15995)
         IV size: 16 bytes
         replay detection support: Y
         Anti replay bitmap:
          0xFFFFFFFF 0xFFFFFFFF
    outbound esp sas:
      spi: 0x963F87BC (2520745916)
         transform: esp-aes-256 esp-sha-hmac no compression
         in use settings ={L2L, Tunnel, PFS Group 2, IKEv2, }
         slot: 0, conn_id: 62328832, crypto-map: NebraskaLink_map
         sa timing: remaining key lifetime (kB/sec): (3960242/15995)
         IV size: 16 bytes
         replay detection support: Y
         Anti replay bitmap:
          0x00000000 0x00000001`