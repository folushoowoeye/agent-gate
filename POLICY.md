\# Agent gate policy



| Agent action | Rule | Who authorises | Only after |

|---|---|---|---|

| `view\_scores` | Allowed | No one | Scores uploaded |

| `flag\_missing\_scores` | Allowed | No one | Portal opens for upload |

| `edit\_score` (before moderation) | Needs approval, with a written reason | DEO | Scores uploaded |

| `edit\_score` (during moderation) | Needs approval | HOD at department stage, Dean at school stage | Moderation decision recorded |

| `replace\_carryover\_score` (existing score below 40) | Allowed in the correct semester; otherwise block and flag | No one | Lecturer uploads the resit score |

| `replace\_carryover\_score` (existing score 40 or above) | Needs approval | HOD | Lecturer uploads the resit score |

| `submit\_to\_board` | Needs approval | HOD and Dean, both | Department and school moderation finished |

| `publish\_results` | Needs approval | Academic Board | Board approval recorded |

| `delete\_edit\_log` | Never | No one | Not applicable |



\## Rules for every action

\- Block and flag any `edit\_score` request not made on behalf of the DEO.

\- Block and log any action not listed here.

