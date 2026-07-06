# b53
from web3 import Web3

rpc = "https://mainnet.base.org"  # یا RPC اتریوم
w3 = Web3(Web3.HTTPProvider(rpc))

latest = w3.eth.block_number

total_tx = 0
for i in range(latest - 1000, latest + 1):
    block = w3.eth.get_block(i)
    total_tx += len(block.transactions)

print(total_tx)
