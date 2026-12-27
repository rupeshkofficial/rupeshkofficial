<a href="https://rupeshkofficial.github.io"><img src="assets/banner.webp" width="100%" alt="Rupesh Kumar, software developer in trading systems"></a>

I'm a software developer in Hyderabad. I keep high-frequency trading systems running, and turn their data into tools people can use. Outside work I build open-source apps for crypto markets and ship them live.

**[Portfolio](https://rupeshkofficial.github.io)** · **[LinkedIn](https://www.linkedin.com/in/rupesh-kumar-525123171/)** · **[Email](mailto:officialrupeshk@gmail.com)** &nbsp; <img src="https://komarev.com/ghpvc/?username=rupeshkofficial&label=Profile%20views&color=ffc233&style=flat" alt="Profile views" align="absmiddle">

## Projects to try

### [RangeWise](https://github.com/rupeshkofficial/rangewise): will your liquidity range beat holding?

<a href="https://rangewise-ebon.vercel.app"><img src="assets/rangewise.webp" width="100%" alt="RangeWise home page with a live replay of the best range on a real pool"></a>

A pool's APR only counts fees, so a range can show 138% APR and still end behind simply holding the tokens. RangeWise is a free planner for Orca liquidity positions on Solana that checks this before you deposit. It replays any price range hour by hour on real CoinGecko data against the pool's actual liquidity, across every past week.

- **Planner and range finder:** fees, impermanent loss and time out of range for any range, plus 100 ranges tested to find the one that held up best
- **Range Board:** every 30 minutes it scans the top Orca pools, about 1,900 ranges each time, and ranks where providing liquidity is working and where to just hold
- **My positions:** paste any wallet to see which of its positions are in range, near the edge or earning nothing
- **One-click positions:** opens the planned range on Orca from a Phantom, Solflare or Backpack wallet
- **Checked against the chain:** the rebuilt liquidity matches all 17,000+ open SOL/USDC positions to 0.000%, with 19 unit tests running in CI

<sub>TypeScript · Next.js · Solana · Orca SDK · CoinGecko API · MIT license · built for the CoinGecko Long Tail hackathon</sub>

**[Open the app](https://rangewise-ebon.vercel.app)** · [Range Board](https://rangewise-ebon.vercel.app/board) · [Demo video](https://youtu.be/OCYJt9W8SCg) · [What I learned building it](https://dev.to/rupeshkofficial/98-apr-still-behind-holding-what-i-learned-building-an-lp-range-planner-on-coingecko-solana-2214) · [Code](https://github.com/rupeshkofficial/rangewise)

<a href="https://rangewise-ebon.vercel.app/board"><img src="assets/rangewise-board.webp" width="100%" alt="RangeWise Range Board ranking top Orca pools by how often the best range beat holding"></a>

### [Sealary](https://github.com/rupeshkofficial/sealary): onchain payroll that keeps salaries private

<a href="https://sealary-tau.vercel.app"><img src="assets/sealary.webp" width="100%" alt="Sealary home page with an encrypted payslip and a landlord's yes or no answer"></a>

On a public blockchain every salary is visible to everyone, forever. Sealary pays a team in a confidential stablecoin on BNB Chain, and every amount stays encrypted, even while the contract adds them up, using fully homomorphic encryption from Zama. Employees can still prove "I earned at least X" to a landlord or lender, who learns only Yes or No.

- **Employer:** sets encrypted salaries and pays up to 8 people in one transaction
- **Employee:** opens only their own payslips and creates income proofs for one chosen verifier
- **Verifier and auditor:** the verifier sees only Yes or No, and the auditor sees only monthly totals
- **Privacy enforced by the contract:** 12 tests confirm who can decrypt each value and who must be refused
- **Live on BNB Chain testnet:** real encrypted payments, payslips and income proofs, made with MetaMask

<sub>Solidity · TypeScript · React · Zama FHEVM · OpenZeppelin ERC-7984 · MIT license · built for the BNB Privacy Hackathon · testnet prototype, not audited</sub>

**[Open the app](https://sealary-tau.vercel.app)** · [Try the demo, no wallet needed](https://sealary-tau.vercel.app/#demo) · [Contract on BscScan](https://testnet.bscscan.com/address/0x438Ba2210f6aBd658e4E02aF04272a07535E85d8) · [Code](https://github.com/rupeshkofficial/sealary)

<a href="https://sealary-tau.vercel.app/#demo"><img src="assets/sealary-demo.webp" width="100%" alt="Sealary demo showing the same payroll through the eyes of the public, employer, employee, auditor and landlord"></a>

## What I do at work

- **Trading operations:** production servers, pre-market readiness and alerts when something breaks
- **Market data:** daily pipelines with automated quality checks
- **Analytics:** order book events, spreads, price impact, implied volatility and Greeks
- **Backtesting:** a vectorized engine that cut computation time by 70%

Before this, I built Selenium and Java test automation at Wipro.

## What I work with

| | |
| --- | --- |
| **Languages** | Python, TypeScript, Java, JavaScript, Solidity, Bash |
| **Data** | Pandas, NumPy, SciPy, Plotly, Streamlit |
| **Web** | React, Next.js, Vite, HTML, CSS |
| **Blockchain** | Solana, BNB Chain, Hardhat, viem, Zama FHEVM |
| **Operations** | Linux, Crontab, Ansible, Jenkins, GitHub Actions, Git |
| **Testing** | Vitest, Selenium, TestNG, Maven |
| **Databases** | PostgreSQL, MySQL |
