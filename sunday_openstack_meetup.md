https://etherpad.opendev.org/p/fosdem26-openstack-BoF

Attendance:
    Duncan Thomas
    Max Harmathy
    Jan Mußmannxx
    Pascal Kretzer
    Robert Volkmann
    Wes Wilson
    Robert Schmidt
    Marc Schöchlin 
    Michiel Piscaer
    Francesco Di Nucci (aka d1nuc0m)
Claudiu Belu
Łukasz Zalewski
Ussy
Ildiko Vancsa
Gabriel Cossette (Cybera - From Canada) 
Kurt Garloff
Felix Kronlage-Dammers (fkr)
Nathan Malo
Erica Windisch
Jean-F. Vogelbacher (just a guest,  I am new to OS :) )


Topics:
  Show of hands  
    Who is contributing to OpenStack - 5 
    using OpenStack libraries - Kata runtime RS
    Who is using OpenStack -
    Operator - 21
Public - 6
Private - 17
     Enduser - 1

Ops Meetup - no attendees from Berlin 
some interest in person

OpenInfra Days (ROadshows)
needs small group to assist in the organization

Mitaka - 1
Queens - 2
Train -1
Ussari - 1 
Victoria - 2
Wallaby - 1
Xena - 1
Yoga - 6
Zed - 1

Bobcat - 2
Caracal - 9
Dalmatian - 1
Epoxy - 5
pre-Hibiscus - 3

Deployment methods
Kolla- Ansible - 8
OpenStack-Ansible - 0
OoO - 0
OpenStack-Helm - 0
Sunbeam - 
openstack-charm - 3 
Puppet/OpenVox - 2
Atmosphere (https://github.com/vexxhost/atmosphere/) - 1
Yaook (https://yaook.cloud/) - 2
Debian packages - 2

Issues
migration from policy model scary, reason for being on Victoria concerns with RBAC
Documentation - 

RBAC 

Heat - no longer deploying(Arnaud) most folks using Terraform

Networking
OVS - 9
OVN - 12
linuxbridge - 1
l2gateway - 0

Block Storage
Cinder - 19 - bug and a patch in progess
Ceph - 18
  NetApp (NAS) - 2 vast and weka
  huawei

Object storage
Ceph - 10 
using Swift? or something else swift!!  - 4 


Skyline -3
 
 live migration - cinder and nova out of sync, run script(Arnaud will share) script checks for mismatches so they can be checked. Kurt 10 year old issue
 Nova - io threads - Thank you!!
 
 Networking appliances - libvirt issue of uuids needs to have the xml update only in cold migrations
 
 Octavia - scheduling VMs in different AZs using a placement filter. Anti-infinity doesn't work in Nova, makes it non-HA possibly. Concurrancy issue
 Octavia - during failover it can hang. Issue in yaook
 
 Neutron - race condition rally creates and deletes too quickly causing eventual out of memory not as bad as OOM.
 
 Barbican - ephemiral key being created.


Come to Public Cloud SIG :)
-> https://wiki.openstack.org/wiki/PublicCloudSIG

Fill out our survey:) https://openinfra.org/about/diversity

OpenStack Ops Radio Hour
- Meeting information:
    * https://wiki.openstack.org/wiki/Operations/Meetups
    * https://etherpad.opendev.org/p/openstack_ops_radiohour
- Survey (open till February 25): https://openinfrafoundation.formstack.com/forms/openstack_ops_radio_hour_survey

