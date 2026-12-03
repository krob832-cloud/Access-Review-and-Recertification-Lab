# Microsoft Entra Access Review and Recertification

## Objective

I ran a manual access review in the Roberts Financial Group lab tenant to identify three ways access can outlast its business purpose: an account left enabled after offboarding, department access left over after a transfer, and an administrative role retained after temporary coverage ended. I used simulated HR and resource-owner records to make decisions, then used live Microsoft Entra views and audit logs to verify the changes.

### Skills Learned

- Compared directory group memberships and direct role assignments with documented business need.
- Recorded Keep, Remove, and Pending decisions with a rationale for each.
- Applied least privilege by removing superseded access while preserving access that supported ongoing duties.
- Verified remediation using account properties, before-and-after membership lists, and audit events.

### Tools Used

- [Microsoft Entra admin center](https://entra.microsoft.com/) for reviewing users, groups, and directory roles.
- [Microsoft Entra audit logs](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-audit-logs) for tracing account and access changes.
- [Microsoft Entra access review concepts](https://learn.microsoft.com/en-us/entra/id-governance/access-reviews-overview) as a reference for the manual recertification workflow.

## Steps

### 1. Establish the baseline and record decisions

I reviewed the direct members of `RFG-Finance-Users` and checked each account's directory profile. The three accounts were enabled and their department and job title fields were blank. I used the simulated business records to establish whether each membership was still justified.

<img width="1440" height="812" alt="01-finance-before" src="https://github.com/user-attachments/assets/a7fbf406-ac46-4ccb-9f02-569c92190e3c" />

*Ref 1. The original Finance group had three direct members.*

| Account or entitlement | Decision | Business justification |
| --- | --- | --- |
| Cristian Martinez · Finance membership and cloud sign-in | Remove membership and disable account | The simulated HR record confirmed he had left RFG. His cloud account was still enabled and directly assigned to Finance. |
| Jacquelyn Martinez · Finance membership | Keep | The simulated Finance owner confirmed that she still needed access for monthly reconciliations. |
| Khori Roberts · Finance membership | Pending | A Finance business need or approved exception was awaiting owner confirmation. No membership change was made. |
| Khori Roberts – Lab Admin · Billing Administrator and License Administrator | Keep both | The separate lab administration account still manages subscriptions and license assignments. |
| Keshawn Bolt · Sales, Finance, and MFA Pilot | Remove Sales. Keep Finance and MFA Pilot. | The simulated transfer approved Finance access and ended the need for Sales access. MFA Pilot membership served a separate IT purpose. |
| Victoria Byers · Helpdesk Administrator and Helpdesk group | Remove the role. Keep the group. | Simulated temporary password-reset coverage ended. Victoria still worked on the helpdesk. |

### 2. Remediate the enabled account left behind after offboarding

I removed Cristian from `RFG-Finance-Users` and verified that Jacquelyn and Khori remained. The group audit log recorded a successful removal on December 2 at 3:03:58 PM local time. I then disabled Cristian's unsynced cloud account and verified the change in both the profile and audit details. The simulated HR offboarding record was the basis for this decision. Test sign-in activity was controlled by the lab operator.

<img width="1439" height="812" alt="02-finance-after" src="https://github.com/user-attachments/assets/4e31dc6b-9efa-4256-81b8-671c64e740d0" />

*Ref 2. Jacquelyn and Khori remained in Finance after Cristian's removal.*

<img width="1440" height="900" alt="03-finance-removal-audit" src="https://github.com/user-attachments/assets/f2053c6e-b6f2-4057-a9c0-80759ee804f9" />

*Ref 3. Entra recorded a successful group removal on December 2.*

<img width="1440" height="811" alt="04-finance-removal-details" src="https://github.com/user-attachments/assets/954cc07e-b5b1-4a58-968e-10a612688605" />
*Ref 4. The event identifies RFG-Finance-Users as the membership removed.*

<img width="1440" height="811" alt="05-cristian-enabled-before" src="https://github.com/user-attachments/assets/2ae747be-e1c7-4d7b-86b8-9d99c5657050" />

*Ref 5. Cristian’s cloud account was still enabled before remediation.*

<img width="1440" height="811" alt="06-cristian-disabled" src="https://github.com/user-attachments/assets/bb7c24c1-bdb2-41a6-8651-a75a136f2a22" />

*Ref 6. The Entra profile shows Account enabled set to No.*

<img width="1440" height="811" alt="07-cristian-disable-audit" src="https://github.com/user-attachments/assets/57f58895-c2c9-4e2a-95ad-712a1b2c0acc" />

*Ref 7. Modified Properties records the account disable.*

### 3. Remove access accumulated after a transfer

I simulated an incomplete transfer by adding Keshawn to Finance while temporarily retaining Sales membership. I then removed Sales and verified that Finance and MFA Pilot remained. The removal event at 10:13:42 AM local time on December 3 identified the Sales group in Modified Properties.

<img width="1440" height="812" alt="08-keshawn-before" src="https://github.com/user-attachments/assets/8553a16b-b7e8-47f3-a56f-7da533a1b6ef" />

*Ref 8. The staged transfer left both department groups assigned.*

<img width="1440" height="812" alt="09-keshawn-after" src="https://github.com/user-attachments/assets/22a7abb1-42d0-4957-a733-12b8f61ddbdc" />

*Ref 9. The updated group list shows Finance and MFA Pilot.*

<img width="1440" height="811" alt="10-keshawn-removal-audit" src="https://github.com/user-attachments/assets/fddbc01d-ec76-44e0-8680-ebc1110f4603" />

*Ref 10. The audit detail identifies the removed Sales membership.*

### 4. Remove an administrative role that outlasted its business purpose

Victoria held a direct, directory-wide **Helpdesk Administrator** assignment. In the lab scenario, the temporary coverage that justified it ended. I removed the role and verified that her `RFG-IT-Helpdesk` group membership remained.

<img width="1440" height="773" alt="11-victoria-role-before" src="https://github.com/user-attachments/assets/83e3e2bb-94a9-4690-badd-1eced6874b60" />

*Ref 11. Before remediation, Victoria had a direct Helpdesk Administrator assignment at directory scope.*

<img width="1440" height="811" alt="12-victoria-role-removal-audit" src="https://github.com/user-attachments/assets/3d4e587a-7c50-4141-a47b-e8be5bf8baef" />

*Ref 12. Modified Properties shows Helpdesk Administrator as the old value with the new value blank.*

<img width="1440" height="771" alt="13-victoria-helpdesk-membership" src="https://github.com/user-attachments/assets/0c5f3977-a9f9-4455-8ba4-6b9f8d090ca3" />

*Ref 13. Victoria retained helpdesk group membership after the role removal.*

### 5. Track the open recertification decision

The Finance owner still needs to confirm whether Khori's original account has a current Finance business need. The membership remains pending that decision. The Billing Administrator and License Administrator roles on the separate lab administration account were reviewed and retained for ongoing duties.

<img width="1440" height="811" alt="14-lab-admin-recertification" src="https://github.com/user-attachments/assets/422cb79a-a505-43d2-8d84-fb01531d13b9" />

*Ref 14. Both directory roles were reviewed and retained for ongoing lab administration.*
