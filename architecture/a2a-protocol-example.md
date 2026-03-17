# A2A Protocol — How Our Agents Talk to Each Other

## The Problem
When you have multiple AI agents, free-form chatting creates chaos:
- Messages get lost
- Context bleeds between agents
- No one knows who should respond to the user
- Infinite ping-pong loops

## Our Solution: Structured Task Cards

Every cross-agent request follows this format:

```markdown
@TargetAgent [TASK]
taskId: T{date}-{sequence}
from: SourceAgent
to: TargetAgent
channel: group-or-private
goal: One-line description
input:
- Context item 1
- Context item 2
done_when:
- Success criteria 1
- Success criteria 2
deadline: 30m
reply_to: SourceAgent
```

## Response Protocol

### Immediate Confirmation
```markdown
@SourceAgent Confirmed
taskId: T20260315-001
ETA: 30m
Current action: Starting investigation
```

### Completion
```markdown
@SourceAgent Completed
taskId: T20260315-001
Summary: Found and fixed the issue
Output: /path/to/result
```

### Blocked
```markdown
@SourceAgent Blocked
taskId: T20260315-001
Blocker: Missing API credentials
Investigated: A, B, C
Need: @Owner to confirm credentials
```

## Error Handling

| Scenario | Action |
|----------|--------|
| No response in 5 min | Resend task card once |
| No response in 10 min | Alert secretary → escalate to owner |
| Downstream blocked | Upstream has 3 options: self-handle, reassign, escalate |
| 3 rounds without resolution | Mandatory escalation to owner |

**Iron rule: Downstream blocked + Upstream waiting = Deadlock. Forbidden.**

## Key Design Decisions

1. **Single exit**: Only one agent responds to the user per task chain
2. **No mind-reading**: Downstream only reads what's in the task card, never infers missing context
3. **Max 3 rounds**: Prevents infinite loops
4. **Structured over free-form**: Task cards over casual messages
