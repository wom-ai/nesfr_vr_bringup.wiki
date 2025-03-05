# FastDDS Setup to use a dedicated network interface 
* https://github.com/wom-ai/nesfr_vr_bringup/commit/2659d6731ccc64eaa4d9874400b1e496d1c2c266

## FastDDS
* https://robotics.stackexchange.com/questions/102329/limit-ros-traffic-to-specific-network-interface
* https://fast-dds.docs.eprosima.com/en/latest/fastdds/transport/whitelist.html

```
export FASTRTPS_DEFAULT_PROFILES_FILE=/work/fastdds.xml
```
* Sample `fastdds.xml`
```xml
<?xml version="1.0" encoding="UTF-8" ?>
<profiles xmlns="http://www.eprosima.com/">
        <transport_descriptors>
                <transport_descriptor>
                        <transport_id>CustomTcpTransportWhitelistAddress</transport_id>
                        <type>UDPv4</type>
                        <interfaceWhiteList>
                                <address>192.168.2.2</address>
                        </interfaceWhiteList>
                </transport_descriptor>
        </transport_descriptors>
        <participant profile_name="CustomTcpTransportWhitelistAddressParticipant" is_default_profile="true">
                <rtps>
                        <useBuiltinTransports>false</useBuiltinTransports>
                        <userTransports>
                                <transport_id>CustomTcpTransportWhitelistAddress</transport_id>
                        </userTransports>
                </rtps>
        </participant>
</profiles>
```