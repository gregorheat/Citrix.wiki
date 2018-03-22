## CONFIGURATION

**ThinOS Lite 2.5.009**

**Netscaler12.0 57.19.nc**

**Xendesktop7.15LTSR**





## WYSE CLIENT SETTINGS

AddCertificate=xxxx.cer

Signon=yes

PnliteServer=https://NETSCALERVIPDNS/ CAGAuthMethod=RSA+LDAP _(If you use two factor auth you need to add RSA)_


## NETSCALER SESSION POLICY SETTINGS

REQ.HTTP.HEADER User-Agent CONTAINS WTOS/1.0 && REQ.HTTP.HEADER X-Citrix-Gateway EXISTS

## NETSCALER SESSION PROFILES SETTINGS

**CLIENT EXPERIENCE tab**

_Tick the box_ Display Home Page

Home Page = https://dns_storefront_trafficmanagement_vip/Citrix/Storeweb

Clientless Access = On

Plug-in Type = Windows/Mac OS X

_Tick the box _ Sign-on to web Applications _Tick the box _

Credential Index = SECONDARY

**SECURITY Tab**

Default Authorization Action = ALLOW

Secure Browser = ENABLED

**PUBLISHED APPLICATIONS Tab**

ICA Proxy = ON

Web Interface Address = https://dns_storefront_trafficmanagement_vip/Citrix/Storeweb

Web Interface Address type = IPV4

Single Sing-on Domain = yourdomaindns