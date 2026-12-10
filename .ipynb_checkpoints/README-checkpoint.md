
# Sauti Salama 🇰🇪
### Exploring Digital Threats and Online Safety in Kenya

![Sauti Salama](./images/sauti-salama.png)

**Author:** Janine Robi Makorre

## 1. Project Overview

Sauti Salama, meaning "Safe Voice" in Kiswahili, is a research-informed digital safety initiative aimed at helping journalists in Kenya navigate digital threats and make informed decisions about their online safety.

This project explores documented digital threats in Kenya, assesses the relevance of privacy-enhancing technologies such as Tor, and translates the findings into a proposed digital safety learning toolkit.

### Key Highlights

- Exploration of documented digital threats in Kenya.
- Analysis and visualization of publicly available data.
- Threat modelling focused on journalists.
- Comparative assessment of digital safety tools.
- Development of a scenario-based digital safety toolkit concept.

## 2. Business Problem

Digital platforms have become essential to accessing information, communicating and sharing stories. However, online harassment, internet restrictions, surveillance risks and disinformation can undermine the safety of journalists and their ability to carry out their work.

This project explores how digital safety technologies and accessible learning resources can help journalists better understand and respond to these threats.

## 3. Key Stakeholders

| Stakeholder | Interest |
|---|---|
| Journalists | Personal safety, privacy and protection of sources |
| Media organizations | Staff safety and continuity of reporting |
| Digital rights organizations | Internet freedom and digital safety awareness |
| Privacy technology communities | Accessibility and adoption of privacy-enhancing tools |
| Kenyan internet users | Safe and reliable access to information |

## 4. Key Business Questions

- What digital threats have been documented in Kenya?
- Which groups are affected by these threats?
- What information could be compromised, by whom and with what consequences?
- How can Tor and complementary digital safety measures help address these threats?
- How can these findings inform the development of an accessible digital safety toolkit?

## 5. Data Overview

The project uses secondary data collected from publicly available research, reports and digital rights publications.

| Dataset | Description | Records |
|---|---|---:|
| Digital Threat Evidence | Documented threats, affected groups, periods and supporting sources | 6 |
| Quantitative Evidence | Published statistics and indicators relating to digital safety and internet freedom | 8 |

### Data Sources

- [ARTICLE 19](https://www.article19.org/wp-content/uploads/2023/05/Going-Upstream_PROTECT_FINAL_18.05.23-web.pdf)
- [Open Observatory of Network Interference (OONI)](https://ooni.org/post/2025-kenya-blocked-telegram-kcse-exams/)
- [Amnesty International](https://www.amnesty.org/en/documents/afr32/0471/2025/en/)
- [Internet Society Pulse](https://pulse.internetsociety.org/)
- [Freedom House](https://freedomhouse.org/)

The datasets are exploratory and are not intended to be representative of the entire Kenyan population.

## 6. Methodology

The project adopted an exploratory research approach involving:

1. Review of publicly available reports and research.
2. Collection and organization of documented digital threats.
3. Exploratory data analysis using Python and Pandas.
4. Data visualization using Matplotlib.
5. Threat modelling and comparative assessment of digital safety tools.
6. Translation of research findings into practical learning scenarios.

**Tools used:** Python, Pandas, Matplotlib and Jupyter Notebook.

[View the full exploratory data analysis](./index.ipynb)

## 7. Results and Key Findings

### Distribution of Documented Digital Threats

![Distribution of documented digital threats](./images/digital-threats.png)

Four categories of digital threats were identified within the selected records:

- Online harassment
- Platform blocking
- Internet disruption
- Targeted disinformation

Online harassment and platform blocking appeared most frequently within the collected records. However, this does not establish their prevalence across Kenya.

The documented cases also highlight recurring platform restrictions and digital safety concerns affecting different groups of internet users.

### Internet Freedom in Kenya (2024–2025)

![Internet freedom in Kenya 2024–2025](./images/internet-freedom.png)

The recorded internet freedom score declined from 64 out of 100 in 2024 to 58 out of 100 in 2025.

This represents a six-point decline, suggesting a deterioration in internet freedom during the period studied. The figures alone do not establish the specific causes of this decline.

### Online Harassment and Violent Threats

- 75% of 61 surveyed women journalists reported experiencing online harassment.
- 9 out of 31 interviewed respondents reportedly received violent threats.

These findings highlight the importance of digital safety and personal security among the groups studied.

The figures come from different studies and should not be directly compared or generalized to the wider population.

## 8. Threat Model

The following threat model explores potential security risks faced by journalists, the information they may need to protect, potential threat actors and the consequences of compromised information.

| Information at Risk | Potential Threat Actors | Potential Exposure | Possible Impact | Protective Measures |
|---|---|---|---|---|
| Confidential source identities | Surveillance actors, malicious individuals | Compromised communications or devices | Retaliation, intimidation or physical harm | Secure communication, device security and data minimization |
| Private communications | Cybercriminals, surveillance actors | Phishing, insecure communications or account compromise | Exposure of sensitive conversations | End-to-end encryption and multi-factor authentication |
| Browsing activity and IP address | Network operators, surveillance actors, online trackers | Network monitoring and tracking | Profiling, identification or targeted surveillance | Tor Browser and HTTPS |
| Personal information and location | Online harassers, malicious individuals | Public profiles, metadata or data leaks | Doxxing, harassment and physical safety risks | Privacy settings, metadata removal and limited information sharing |
| Unpublished stories and research | Cybercriminals, interested adversaries | Device theft or unauthorized access | Loss of confidentiality and compromised reporting | Device encryption, secure backups and access controls |
| Account credentials | Cybercriminals, malicious individuals | Phishing or password reuse | Account takeover and impersonation | Password managers and multi-factor authentication |

### Extent of Potential Damage

The consequences of compromised information can extend beyond financial or reputational damage.

Exposure of confidential sources, sensitive communications or location information may have serious implications for the physical safety of journalists and their sources.

Compromised accounts and unpublished research may also undermine journalistic credibility, disrupt reporting and discourage sources from sharing sensitive information.

This is a preliminary threat model. The scenarios describe potential risks rather than verified incidents, confirmed threat actors or measured probabilities.

## 9. Comparative Digital Safety Assessment

The assessment examines how different technologies and practices could address the identified threats.

| Tool or Practice | Primary Function | Potential Application | Limitation |
|---|---|---|---|
| Tor Browser | Private web browsing | Reducing IP exposure and accessing restricted websites | Cannot prevent harassment or guarantee anonymity |
| Orbot | Routing supported mobile traffic through Tor | Improving mobile privacy | Protection depends on application and device configuration |
| Tor Bridges | Alternative access to the Tor network | Connecting when direct Tor access is restricted | Bridges may also be blocked |
| Snowflake | Censorship circumvention | Connecting to Tor through volunteer-operated proxies | Effectiveness depends on network conditions |
| End-to-end encrypted messaging | Protecting communication content | Confidential communication with sources | Does not protect against compromised devices |
| Multi-factor authentication | Account protection | Reducing account takeover risks | Does not prevent all phishing attacks |
| Offline resources and backups | Digital resilience | Preparing for internet disruptions | Cannot independently restore connectivity |
| Fact-checking and source verification | Information reliability | Identifying misleading information | Requires reliable evidence and human judgment |

### Assessment Against Documented Threats

| Digital Threat | Relevance of Tor | Complementary Measures |
|---|---|---|
| Online harassment | Can reduce exposure of browsing activity but cannot prevent harassment | Account privacy, documentation and reporting |
| Platform blocking | May enable access to restricted online services, depending on network conditions | Bridges, Snowflake and alternative communication channels |
| Internet disruption | Cannot restore connectivity during a complete internet shutdown | Offline resources, backups and alternative connectivity |
| Targeted disinformation | Does not verify the accuracy of information | Fact-checking, media literacy and source verification |

### Assessment Findings

Tor is particularly relevant to threats involving browsing privacy and restricted access to information. However, it cannot independently address every digital safety concern.

An effective digital safety approach requires a combination of technologies, protective practices and user awareness.

This comparative assessment is qualitative and documentation-based. It is not an experimentally validated benchmark.

### Supporting Resources

- [Tor Project Documentation](https://support.torproject.org/)
- [Tor Project](https://www.torproject.org/)
- [Orbot](https://orbot.app/)
- [Electronic Frontier Foundation – Surveillance Self-Defense](https://ssd.eff.org/)

## 10. Sauti Salama: The Proposed Solution

Based on the research findings, Sauti Salama is proposed as an accessible, scenario-based digital safety learning toolkit designed primarily for journalists in Kenya.

Rather than presenting Tor as a universal solution, the toolkit will help users understand which tools and practices are appropriate for different digital threats, how to use them and where their limitations lie.

### Proposed Learning Areas

| Learning Area | Focus |
|---|---|
| Privacy and anonymity | Understanding online privacy and using privacy-enhancing tools |
| Access to information | Understanding censorship and circumvention technologies |
| Personal digital safety | Protecting accounts, personal information and communications |
| Digital resilience | Preparing for internet disruptions and identifying misleading information |

### Scenario-Based Learning

The toolkit will use fictional but realistic scenarios inspired by documented digital threats.

| Scenario | Learning Focus |
|---|---|
| Restricted access to information | Understanding censorship and exploring circumvention tools |
| Online harassment | Personal privacy, account protection and responding to harassment |
| Internet disruption | Preparedness, offline resources and continuity |
| Targeted disinformation | Fact-checking and source verification |

### Design Considerations

- Simple and accessible language.
- Practical, relatable examples.
- Step-by-step guidance.
- Links to trusted digital safety resources.
- Mobile-friendly design.
- Consideration for users with limited internet connectivity.
- Availability of learning resources in English and Kiswahili.

## 11. Conclusion and Recommendations

The findings highlight the importance of digital privacy, access to information and digital safety awareness in Kenya.

While technologies such as Tor can help address certain digital threats, they are most useful when combined with complementary protective measures and an understanding of their limitations.

Based on the findings, the project recommends:

- Increasing awareness of privacy-enhancing technologies.
- Promoting digital safety education among journalists.
- Providing practical, scenario-based learning resources.
- Encouraging the adoption of appropriate security practices.
- Developing accessible and locally relevant digital safety resources.

### Project Limitations

- The research relies on a small collection of secondary data.
- The findings are not nationally representative.
- The effectiveness of the assessed tools has not been independently evaluated under Kenyan network conditions.
- The threat model is preliminary and has not been validated with journalists.
- The proposed learning toolkit has not yet been tested with its intended users.

## 12. Next Steps

- Expand the collection of documented digital threats.
- Engage journalists to better understand their digital safety needs.
- Refine the threat model based on insights from journalists.
- Develop an interactive prototype of Sauti Salama.
- Conduct usability testing and refine the toolkit based on feedback.
- Develop learning resources in both English and Kiswahili to improve accessibility and reach.

---

**Sauti Salama — Bridging the gap between digital safety technologies and the people who could benefit from them.**