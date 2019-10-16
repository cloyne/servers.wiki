# YAML concepts

A docker-compose file is basically a series of `docker run` commands, turned into a structured data format instead of a list of command line parameters.
So each `:` is a variable assignment.

# Network in docker-compose

When you want to define a network for services in a docker-compose file to run in the syntax is as follows:

    networks: 
      <network_name>:
        driver: bridge
        ipam:
          config:
            - subnet: '<ipv4_address>/<address_range>'

An example for the subnet would be `subnet: '172.168.0.0/24'`

Then under each service you want to add to a network you place a corresponding `networks:` tag, as such:

    <service_name>:                                                                                                                                                                                                                                                                                                                     
      image: <image_name>                                                                                                                                                                                                                                                                                                
      container_name: <container_name>                                                                                                                                                                                                                                                                                                    
      networks:                                                                                                                                                                                                                                                                                                                
        <network_name>:                                                                                                                                                                                                                                                                                                               
          ipv4_address: <ipv4_address>
And the `<ipv4_address>` under the service must be in the subnet the network provides. Further note that one service may be part of multiple networks.