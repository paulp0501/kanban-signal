# kanban-signal

Doorbell signal for Paul's Bot Kanban push channel (card 61).
signal.json carries no task content: sequence, timestamp, an
HMAC of the board state, event type, and an Ed25519 signature
from the Mac mini. A Muse hook verifies the signature and wakes
an agent, which reads the board over SSH.
