# DEX Swapper

![DEX Swapper: selling and buying DNX with ready amounts, live quotes and sending of USDC](assets/dex-swapper-dnx-trading-console-swap-panel.png)

DEX Swapper is a web app for swapping between DNX and USDC on Ethereum. An ordinary swap means going through several wallet windows. Here the price, the amount, the gas and the state of the transaction are on one screen, and an amount you use often is one click.

It is made for this one pair, not for every token there is.

## Tech stack

| Layer | Technologies |
|---|---|
| Application | Python, FastAPI, Web3.py |
| Network | Ethereum, Uniswap, 1inch |
| Interface | HTML, CSS, JavaScript, WebSocket |

## Prices and balances

The top of the page shows the current block, the price of ETH and DNX, and how much ETH, DNX and USDC is in the wallet. They stay in view while you prepare a swap.

## Swaps

Selling and buying have a panel each. The buttons hold ready amounts, from 1,000 to 25,000 DNX when selling and from 50 to 1,000 USDC or everything when buying. There are two sets of them: one uses the gas from the settings, the other the gas you type in yourself.

Any other amount can be typed in too. The live quote says how much you would get, how much at least after slippage, and what the same amount is worth on MEXC. The estimated cost of the transaction is under it.

## Sending USDC and ETH

USDC and ETH can be sent from the same screen, as a ready amount, your own amount or the whole balance. Recipients you use again and again, for example a deposit address on an exchange, are saved in the address book under a name, so you choose them from a list and do not copy a long address every time.

## Stuck transactions

Sometimes a transaction waits because the gas was too low. The app finds such transactions and can cancel one of them or all that are waiting. A swap that is on its way can be stopped with **Cancel current swap**, and the log shows live what is happening.

## Settings

The gas for swaps, sending and cancelling is set separately, together with the slippage and how often the quote is refreshed. **Node Settings** show which Ethereum node is in use, test it and switch to another one.

![DEX Swapper settings: gas for swaps, sending and cancelling, slippage and tools for stuck transactions](assets/dex-swapper-settings.png)

---

Private code: [dex-swapper](https://github.com/logicencoder/dex-swapper)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
