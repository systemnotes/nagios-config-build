Nagios config scripts
Works with Nagios v3
Scott McClelland
2008-10-24
Copyright (c) 2009, Wordpro Information Systems

How to generate nagios config files from a list of hostnames.  This is useful
to get a simple configuration working on any number of hosts (tested up to
1000), when they all have similar attributes.  To get different options for
contacts, services, etc., the scripts can be copied and run in a different
directory.

Input: *.dat
Output: output/hosts.cfg, and output/hostgroups.cfg


1) Place files containing hostnames, one per line with a .dat exension, in the current directory.

2) Run ./nagios-config-build.sh

3) Copy files from output directory to the proper location on the nagios server.

/usr/local/nagios/etc
or
/usr/local/nagios/etc/hosts
or
/usr/local/nagios/etc/objects

=====================================================================
Files:
combinehostgroups.sh
# reads all .dat files, and turns them into hostgroups in myhostgroups.cfg

hostdefine.sh
# read input from all .dat files, and output to myhosts.cfg

mkstat.sh 
# generates myhosts.cfg and hosts.cfg from any .dat files
# in current directory
# hostgroups are generated from .dat file names

nagios-config-build.sh
#Master script that calls up the others and generates output files.
# using myhosts.cfg, and myhostgroups.cfg, generates:
# output/hosts.cfg, and output/hostgroups.cfg

=====================================================================
Notes:

Files generated automatically obtain IP addresses from DNS, so make sure you
can resolve all the hosts.

Hostgroups are created by using the filename;
e.g. abc.dat will generate "abc Group"

Be sure to have write access to the current directory

Use use check_ssh, rather than check-host-alive, since ping is disbled on many
subnets.

=====================================================================
Optional:

Append any standard configs by placing a file in the current directory:
                                                                                                                  
hostgroups.add
hosts.add 


=====================================================================
Sample Files:

== abc.dat ==
abc123
abc456

== output/hosts.cfg ==
# host definition
define host{
use                     generic-host            ; Name of host template to use
host_name               abc123
alias                   abc123
address                 10.10.25.201
check_command           check_ssh
max_check_attempts      10
check_period            24x7
contacts                nagiosadmin
contact_groups          admins
notification_interval   120
notification_period     24x7
notification_options    d,u,r
notifications_enabled   0
       }

# host definition
define host{
use                     generic-host            ; Name of host template to use
host_name               abc456
alias                   abc456
address                 10.10.25.202
check_command           check_ssh
max_check_attempts      10
check_period            24x7
contacts                nagiosadmin
contact_groups          admins
notification_interval   120
notification_period     24x7
notification_options    d,u,r
notifications_enabled   0
       }


== output/hostgroups.cfg ===
# 'station' host group definition
define hostgroup{
hostgroup_name          abc
alias                   abc Group
members               abc123, abc456
       }

