# Intel Mac Auto-Agent

Background agent that automatically manages CPU power based on temperature.

## Commands
- intel-agent status - Show status
- intel-agent start - Start background agent
- intel-agent stop - Stop agent
- intel-agent logs - View logs

## How It Works
Hot (>82C) -> Low Power Mode
Cool (<62C) -> High Performance
Hysteresis prevents rapid switching.

## Install
sudo cp bin/intel-agent /usr/local/bin/intel-agent

Built by @DukeofTrapin
