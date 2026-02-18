# OpenClaw Telegram Bot Troubleshooting Guide

*Based on ai2me-unified debugging session - February 18, 2026*

## Common Issues & Solutions

### 1. Bot Token Swap Issues

**Problem**: After swapping bot tokens between containers, bots don't receive new messages.

**Root Cause**: `telegram/update-offset-default.json` file contains old polling offset that's incompatible with the new bot.

**Symptoms**:
- Bot starts successfully with correct token
- No 401 errors in logs  
- No incoming message events logged
- `getUpdates` returns empty when container is stopped

**Solution**:
```bash
# Delete the offset file
rm -f /path/to/data/telegram/update-offset-default.json

# Restart container
docker restart container-name
```

**Prevention**: Always delete telegram offset files when swapping tokens between containers.

### 2. DM Policy Configuration

**Problem**: Bot doesn't respond to direct messages.

**Root Cause**: `dmPolicy` set to `pairing` or missing `allowFrom` configuration.

**Symptoms**:
- Bot works in group chats
- No response to DMs
- No errors in logs

**Solution**:
```bash
python3 << 'EOF'
import json
f='/path/to/openclaw.json'
d=json.load(open(f))
d['channels']['telegram']['dmPolicy'] = 'open'
d['channels']['telegram']['allowFrom'] = ['*']
json.dump(d, open(f,'w'), indent=2)
EOF

docker restart container-name
```

### 3. Invalid Configuration Keys

**Problem**: Container fails to start or shows "Config invalid" warnings.

**Common Invalid Keys**:
- `channels.telegram.groupAllowlist` (should be `groupPolicy`)
- `agents.list[].talk` (not a valid agent property)
- `gateway.bind = "0.0.0.0"` (should be `"lan"`)

**Solution**:
```bash
# Remove invalid keys
python3 << 'EOF'
import json
f='/path/to/openclaw.json'
d=json.load(open(f))
# Remove invalid keys
if 'groupAllowlist' in d.get('channels',{}).get('telegram',{}):
    del d['channels']['telegram']['groupAllowlist']
json.dump(d, open(f,'w'), indent=2)
EOF
```

### 4. Multiple Bots Same Token (409 Conflicts)

**Problem**: Multiple containers trying to use the same bot token.

**Symptoms**:
- 409 Conflict errors in logs
- "getUpdates conflict" messages
- Intermittent responses

**Solution**: Give each bot its own unique token or disable Telegram on all but one container.

### 5. Model Name Errors

**Problem**: "Unknown model" errors.

**Common Issues**:
- Using `anthropic/claude-sonnet-4-6` (invalid)
- Should be `anthropic/claude-sonnet-4-20250514`

**Solution**:
```bash
python3 << 'EOF'
import json
f='/path/to/openclaw.json'
d=json.load(open(f))
d['agents']['defaults']['model']['primary'] = 'anthropic/claude-sonnet-4-20250514'
json.dump(d, open(f,'w'), indent=2)
EOF
```

### 6. Session Lock Issues

**Problem**: Agent fails with "session file locked" errors.

**Solution**:
```bash
# Delete lock files from HOST path (not inside container)
find /docker/project-name/ -name "*.lock" -delete

# Restart containers
docker compose restart
```

## Diagnostic Commands

### Check Bot Token Validity
```bash
curl -s "https://api.telegram.org/bot<TOKEN>/getMe"
```

### Check for Updates (Container Stopped)
```bash
curl -s "https://api.telegram.org/bot<TOKEN>/getUpdates?limit=5"
```

### Check Container Logs
```bash
docker logs container-name --tail 20
```

### Verify Configuration
```bash
docker exec container-name cat /home/node/.openclaw/openclaw.json | python3 -m json.tool
```

## ai2me-unified Specific Notes

### Container Structure
- **Blue Amaya**: `openclaw-uwcc` (team coordinator)
- **Green Amaya**: `ai2me-cos` (standalone)
- **Executives**: `ai2me-ceo`, `ai2me-cfo`, etc. (each with own token)

### Volume Mounts
```yaml
volumes:
  - ./data/cos:/home/node/.openclaw        # Live config
  - ./workspaces/cos:/home/node/workspace  # Agent files
  - ./config/cos.json                      # Initial template
```

### Token Assignment
- Each bot needs unique token from BotFather
- Never share tokens between active containers
- Templates in `config/*.json` can cause overwrites

## Debugging Workflow

1. **Check container status**: `docker ps`
2. **Verify bot token**: `curl getMe`
3. **Check logs for errors**: `docker logs --tail 20`
4. **Test direct updates**: Stop container, call `getUpdates`
5. **Clear offsets if needed**: Delete `update-offset-default.json`
6. **Fix config issues**: Update JSON, restart container

## Lessons Learned

1. **Token swaps require offset cleanup** - Most critical issue
2. **dmPolicy must match allowFrom** - Common DM failure
3. **Use exact model names** - Avoid version guessing  
4. **Delete locks from host path** - Volume mounts persist
5. **One active bot per token** - Prevent 409 conflicts

---

*Guide compiled from successful resolution of ai2me-unified deployment issues.*