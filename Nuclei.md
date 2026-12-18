# Nuclei

- Scan for known CVEs and misconfigurations.
- A fast, open-source security scanner by ProjectDiscovery that uses templates to find bugs and weak spots in websites, APIs, and servers.

### setup
```
go install -v github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest
```
Downlaoded at : `go/bin/`

### How to use:
```
./nuclei -u https://domain.com
```
### Complete opensource setup:
```
Subfinder/Amass
   |
httpx
   |
Nuclei
   |
OWSAP ZAP
```

### Scanning multiple targets:
Nuclei can handle bulk scanning by providing a list of targets. You can use a file containing multiple URLs.
```
nuclei -list urls.txt
```

### Network scan
This will scan the entire subnet for network-related issues, such as open ports or misconfigured services.
```
nuclei -target 192.168.1.0/24
```

We can use the Nuclei Templates:

https://github.com/projectdiscovery/nuclei-templates
