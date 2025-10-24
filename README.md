# DNS-AXFR.py

DNS-AXFR.py is a Python script designed to perform DNS zone transfers (AXFR) to enumerate subdomains of a target domain. It resolves provided nameservers to IP addresses and attempts to retrieve all DNS records available via zone transfer.

## Features

- Perform DNS zone transfers (AXFR) for a target domain.
- Automatically resolves nameserver hostnames to IP addresses.
- Supports multiple nameservers, separated by commas.
- Works with both IPv4 and IPv6 addresses.

## Requirements

- Python 3
- dnspython library

### Installation

pip3 install dnspython

## Usage

./DNS-AXFR.py -d <DOMAIN> -n <NAMESERVER[,NAMESERVER2,...]>

### Arguments

- -d : Target domain (e.g., zonetransfer.me)
- -n : Nameservers (IP or hostname), separated by commas (e.g., ns1.example.com,81.4.108.41)
- -v : Show script version

### Example

./DNS-AXFR.py -d zonetransfer.me -n 81.4.108.41

## Output

- Prints a message for each successful zone transfer.
- Lists all subdomains found.
- If no zone transfer is allowed, it prints No subdomains found.

## Notes

- The target nameserver must allow zone transfers.
- Make sure you have permission to test the target domain. Unauthorized zone transfers may be illegal.
