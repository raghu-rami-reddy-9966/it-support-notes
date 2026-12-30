# IT Support Notes

Troubleshooting checklists for common IT support issues: Windows, network, and printers.

## General Approach

- [ ] Understand the problem: What changed? When did it start? Who is affected?
- [ ] Reproduce the issue if possible
- [ ] Check the simplest causes first (power, cables, restart)
- [ ] Fix one thing at a time and test after each step
- [ ] Document the cause and solution in the ticket

## Windows Checklist

- [ ] Restart the computer
- [ ] Check for Windows updates and pending restarts
- [ ] Check disk space (File Explorer > This PC)
- [ ] Open Task Manager: check CPU, memory, and disk usage
- [ ] Check Device Manager for driver errors (yellow warning icons)
- [ ] Run `sfc /scannow` in Command Prompt (Admin) for system files
- [ ] Check Event Viewer for recent errors
- [ ] Test in Safe Mode if the system will not start normally

## Network Checklist

- [ ] Check Wi-Fi is on and connected to the correct network
- [ ] Check the network cable and link lights
- [ ] Run `ipconfig` - confirm a valid IP address (not 169.254.x.x)
- [ ] `ping` the default gateway
- [ ] `ping 8.8.8.8` to test internet connectivity
- [ ] `nslookup example.com` to test DNS
- [ ] Try `ipconfig /release` then `ipconfig /renew`
- [ ] Restart the router/switch if many users are affected

## Printer Checklist

- [ ] Check printer power, paper, and toner/ink
- [ ] Check for paper jams and error lights/messages
- [ ] Confirm the correct printer is selected as default
- [ ] Clear stuck jobs from the print queue
- [ ] Restart the Print Spooler service (`services.msc`)
- [ ] Print a test page from the printer itself
- [ ] Reinstall/update the printer driver if needed
- [ ] For network printers, `ping` the printer IP address

## Escalation

If the issue is not resolved, escalate with: user details, device name, error messages/screenshots, steps already tried, and business impact.
