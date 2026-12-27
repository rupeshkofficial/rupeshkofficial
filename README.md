<a href="https://rupeshkofficial.github.io"><img src="assets/banner.webp" width="100%" alt="Rupesh Kumar, Software Developer at HFT"></a>

<p align="center">
  I keep high-frequency trading systems running and turn their data into tools people can use.<br>
  Outside work I build open-source apps for crypto markets and ship them live.
</p>

<p align="center">
  <a href="https://rupeshkofficial.github.io"><img src="https://img.shields.io/badge/Portfolio-ffc233?style=for-the-badge&logo=googlechrome&logoColor=14120a" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/rupesh-kumar-525123171/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:officialrupeshk@gmail.com"><img src="https://img.shields.io/badge/Email-14120a?style=for-the-badge&logo=gmail&logoColor=ffc233" alt="Email"></a>
  <img src="https://komarev.com/ghpvc/?username=rupeshkofficial&label=Profile%20views&color=ffc233&style=for-the-badge" alt="Profile views">
</p>

## Projects

### RangeWise &nbsp;·&nbsp; will your liquidity range beat holding?

<table>
  <tr>
    <td width="50%"><a href="https://rangewise-ebon.vercel.app"><img src="assets/rangewise.webp" alt="RangeWise home page with a live replay of the best range on a real pool"></a></td>
    <td width="50%"><a href="https://rangewise-ebon.vercel.app/board"><img src="assets/rangewise-board.webp" alt="RangeWise Range Board ranking top Orca pools"></a></td>
  </tr>
</table>

A pool's APR only counts fees, so a range can show 138% APR and still end behind simply holding the tokens. RangeWise is a free planner for Orca liquidity positions on Solana that checks this before you deposit, replaying any range hour by hour on real market data against the pool's actual liquidity.

- **Planner and range finder:** fees, impermanent loss and time out of range, with 100 ranges tested to find the one that held up best
- **Range Board:** scans the top Orca pools every 30 minutes and ranks where providing liquidity works and where to just hold
- **My positions:** paste any wallet to see which positions are in range, near the edge or earning nothing
- **Checked against the chain:** rebuilt liquidity matches all 17,000+ open SOL/USDC positions to 0.000%, with tests in CI

<a href="https://rangewise-ebon.vercel.app"><img src="https://img.shields.io/badge/Open_the_app-ffc233?style=for-the-badge" alt="Open the app"></a>
<a href="https://youtu.be/OCYJt9W8SCg"><img src="https://img.shields.io/badge/Demo_video-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Demo video"></a>
<a href="https://dev.to/rupeshkofficial/98-apr-still-behind-holding-what-i-learned-building-an-lp-range-planner-on-coingecko-solana-2214"><img src="https://img.shields.io/badge/Write--up-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white" alt="Write-up on dev.to"></a>
<a href="https://github.com/rupeshkofficial/rangewise"><img src="https://img.shields.io/badge/Code-24292f?style=for-the-badge&logo=github&logoColor=white" alt="Code"></a>

<sub>TypeScript · Next.js · Solana · Orca SDK · CoinGecko API · MIT · built for the CoinGecko Long Tail hackathon</sub>

### Sealary &nbsp;·&nbsp; onchain payroll that keeps salaries private

<table>
  <tr>
    <td width="50%"><a href="https://sealary-tau.vercel.app"><img src="assets/sealary.webp" alt="Sealary home page with an encrypted payslip"></a></td>
    <td width="50%"><a href="https://sealary-tau.vercel.app/#demo"><img src="assets/sealary-demo.webp" alt="Sealary demo showing one payroll through five people's eyes"></a></td>
  </tr>
</table>

On a public blockchain every salary is visible to everyone, forever. Sealary pays a team in a confidential stablecoin on BNB Chain, and every amount stays encrypted, even while the contract adds them up, using Zama's fully homomorphic encryption. Employees can still prove "I earned at least X" to a landlord, who learns only Yes or No.

- **Employer:** sets encrypted salaries and pays up to 8 people in one transaction
- **Employee:** sees only their own payslips and shares income proofs with one chosen verifier
- **Verifier and auditor:** the verifier sees only Yes or No, the auditor only monthly totals
- **Privacy enforced by the contract:** 12 tests confirm who can decrypt each value and who is refused

<a href="https://sealary-tau.vercel.app"><img src="https://img.shields.io/badge/Open_the_app-ffc233?style=for-the-badge" alt="Open the app"></a>
<a href="https://sealary-tau.vercel.app/#demo"><img src="https://img.shields.io/badge/Try_the_demo-14120a?style=for-the-badge" alt="Try the demo, no wallet needed"></a>
<a href="https://testnet.bscscan.com/address/0x438Ba2210f6aBd658e4E02aF04272a07535E85d8"><img src="https://img.shields.io/badge/Contract-F0B90B?style=for-the-badge&logo=bnbchain&logoColor=14120a" alt="Contract on BscScan"></a>
<a href="https://github.com/rupeshkofficial/sealary"><img src="https://img.shields.io/badge/Code-24292f?style=for-the-badge&logo=github&logoColor=white" alt="Code"></a>

<sub>Solidity · TypeScript · React · Zama FHEVM · OpenZeppelin ERC-7984 · MIT · built for the BNB Privacy Hackathon · testnet prototype, not audited</sub>

## At work

<table>
  <tr>
    <td width="50%" valign="top"><b>Trading operations</b><br>Production servers, pre-market readiness, and Slack alerts the moment something breaks</td>
    <td width="50%" valign="top"><b>Market data</b><br>Daily pipelines from download to delivery, with automated quality checks</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><b>Analytics</b><br>Order book events, spreads, price impact, implied volatility and Greeks</td>
    <td width="50%" valign="top"><b>Backtesting</b><br>A vectorized engine that cut computation time by 70%</td>
  </tr>
</table>

Before this, I built Selenium and Java test automation at Wipro.

## Tech I use

<p>
  <img src="https://skillicons.dev/icons?i=python,ts,js,java,solidity,bash,react,nextjs,vite,html,css&perline=11" alt="Python, TypeScript, JavaScript, Java, Solidity, Bash, React, Next.js, Vite, HTML, CSS">
</p>
<p>
  <img src="https://skillicons.dev/icons?i=linux,git,githubactions,jenkins,ansible,postgres,mysql,vitest&perline=11" alt="Linux, Git, GitHub Actions, Jenkins, Ansible, PostgreSQL, MySQL, Vitest">
</p>

Also: Pandas, NumPy, SciPy, Plotly, Streamlit, Selenium, TestNG, Solana, BNB Chain, Hardhat and viem.
