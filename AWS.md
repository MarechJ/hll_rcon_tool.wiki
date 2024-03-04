# Table of Contents
- [Table of Contents](#table-of-contents)
- [Notes](#notes)
  * [Public IP's vs Elastic IP's](#public-ip-s-vs-elastic-ip-s)

# Notes
## Public IP's vs Elastic IP's
When deploying an AWS instance, by default you will be provided with Public IP addresses from a pool of IP's, if you stop your instance this Public IP address will be released and a new IP will be provided. This will affect access to CRCON

To stop this from happening, you need to allocate and Elastic IP, which will be kept until you release it from your account. The IP will stay on your account even if you stop or destroy your instance.

Ensure that you set RCONWEB_EXTERNAL_ADDRESS to your Public IP or Elastic IP.
