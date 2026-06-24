# base221zjj
0x81b057dD6B2bAA9584aE5f129bAd27415A18D1E7
import time
from itertools import combinations
from collections import defaultdict
from web3 import Web3

RPC_URL = "https://mainnet.base.org"

TRANSFER_TOPIC = Web3.keccak(
    text="Transfer(address,address,uint256)"
).hex()

WINDOW_BLOCKS = 20

MAX_EARLY_WALLETS = 15
PAIR_THRESHOLD = 5

ZERO = "0x0000000000000000000000000000000000000000"


def decode_address(topic):
    return "0x" + topic.hex()[-40:]


def main():

    w3 = Web3(Web3.HTTPProvider(RPC_URL))

    if not w3.is_connected():
        raise RuntimeError("Cannot connect")

    print("Connected to Base")
    print("Detecting wallet pair correlations...\n")

    last_block = w3.eth.block_number

    token_wallets = defaultdict(set)

    pair_scores = defaultdict(int)

    while True:

        try:

            current_block = w3.eth.block_number

            if current_block >= last_block + WINDOW_BLOCKS:

                logs = w3.eth.get_logs({
                    "fromBlock": current_block - WINDOW_BLOCKS,
                    "toBlock": current_block,
                    "topics": [TRANSFER_TOPIC]
                })


                for log in logs:

                    token = log["address"]

                    sender = decode_address(
                        log["topics"][1]
                    )

                    receiver = decode_address(
                        log["topics"][2]
                    )


                    if (
                        len(token_wallets[token])
                        < MAX_EARLY_WALLETS
                    ):

                        if sender != ZERO:
                            token_wallets[token].add(
                                sender
                            )

                        if receiver != ZERO:
                            token_wallets[token].add(
                                receiver
                            )


                for token, wallets in token_wallets.items():

                    if len(wallets) < 2:
                        continue


                    for pair in combinations(
                        sorted(wallets),
                        2
                    ):

                        pair_scores[pair] += 1


                print(
                    f"\nBlocks "
                    f"{current_block - WINDOW_BLOCKS}"
                    f" -> {current_block}"
                )


                for pair, score in pair_scores.items():

                    if score >= PAIR_THRESHOLD:

                        print("🤝 Correlated Wallet Pair")
                        print("Wallet A:", pair[0])
                        print("Wallet B:", pair[1])
                        print("Shared launches:", score)
                        print()


                last_block = current_block


            time.sleep(3)


        except Exception as e:

            print("Error:", e)
            time.sleep(5)



if __name__ == "__main__":
    main()
