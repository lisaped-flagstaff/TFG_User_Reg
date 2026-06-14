# Flagstaff User Notify

A lightweight WordPress plugin built for [Log On Play It Right](https://logonplayitright.com.au) by [The Flagstaff Group](https://flagstaffgroup.com.au).

> Providing life skills and employment for people with disability.  
> Our values: Celebrate, Support, Lead and Include.

---

## What It Does

When someone registers on your WordPress site:

1. They can log in straight away (no waiting for approval)
2. The nominated admin receives an email notification with the new user's details and a direct link to their WordPress profile
3. The new user receives a friendly welcome email
4. WordPress's own default admin registration email is suppressed so the admin only receives one clean notification, not two

This plugin was built as a free alternative to the "New User Approve" plugin for the Log On Play It Right course platform — a digital safety course for women with disability, funded through the eSafety Commissioner's Preventing Tech-Based Abuse of Women Grants Program, an Australian Government initiative.

---

## Installation

1. Download or clone this repository
2. Zip the `flagstaff-user-notify` folder if it is not already zipped
3. In your WordPress dashboard go to **Plugins > Add New > Upload Plugin**
4. Choose the zip file and click **Install Now**
5. Click **Activate**

---

## Configuration

Once activated, go to **Settings > User Notify** in your WordPress dashboard.

From the settings page you can:

- Set the admin email address that receives new user notifications
- Customise the subject line and body of the admin notification email
- Customise the subject line and body of the user welcome email
- Send a test email to confirm everything is working before going live

---

## Email Placeholders

You can use the following placeholders anywhere in your email subject lines or body text. They will be automatically replaced with the real values when the email is sent.

| Placeholder | Replaced with |
|---|---|
| `{site_name}` | Your site name |
| `{site_url}` | Your site URL |
| `{display_name}` | The user's display name |
| `{user_login}` | The user's username |
| `{user_email}` | The user's email address |
| `{registered}` | The date and time of registration |
| `{user_edit_url}` | Direct link to edit the user in WordPress admin |
| `{login_url}` | The login page URL |
| `{admin_email}` | The notification admin email address |

---

## Default Email Templates

### Admin notification

**Subject:** New user registered on {site_name}

**Body:**
```
Hi,

A new user has just registered on {site_name}.

Name:     {display_name}
Username: {user_login}
Email:    {user_email}
Date:     {registered}

You can manage this user here:
{user_edit_url}

The Flagstaff Group — Log On Play It Right
```

### User welcome email

**Subject:** Welcome to {site_name}

**Body:**
```
Hi {display_name},

Welcome to {site_name}!

Your account is ready to go. You can log in any time at:
{login_url}

Your username is: {user_login}

If you have any questions please contact us at {admin_email}.

Stay safe online,
The Flagstaff Group — Log On Play It Right
```

Both templates can be fully edited from the Settings page.

---

## Troubleshooting

**Emails are not being delivered**

This is a common WordPress issue unrelated to this plugin. WordPress relies on your server's mail function which many hosts restrict. The recommended fix is to install the free [WP Mail SMTP](https://wordpress.org/plugins/wp-mail-smtp/) plugin and connect it to your email provider (such as Gmail or Microsoft 365).

**I am receiving two admin notification emails**

This plugin suppresses WordPress's default new user admin notification. If you are receiving two emails, another plugin on your site may also be sending registration notifications. Check your active plugins list.

**I want to test without a real registration**

Go to **Settings > User Notify** and use the **Send test email** button. It will send a test notification to your admin address using your own account details as sample data.

---

## Requirements

- WordPress 5.8 or higher
- PHP 7.4 or higher

---

## File Structure

```
flagstaff-user-notify/
└── flagstaff-user-notify.php   Main plugin file
└── README.md                   This file
```

---

## Contributing

This plugin was developed for The Flagstaff Group's Log On Play It Right project. If you find a bug or have a suggestion, please open an issue or submit a pull request.

---

## Licence

This plugin is licensed under the [GPL-2.0+ licence](https://www.gnu.org/licenses/gpl-2.0.html), the same licence used by WordPress itself.

---

## About The Flagstaff Group

The Flagstaff Group's mission is to provide life skills and employment for people with disability. Log On Play It Right is an innovative digital safety course co-designed with women with disability, delivered online and fully accessible with captions, Auslan interpretation, Easy Read formats and audio descriptions.

- Website: [flagstaffgroup.com.au](https://flagstaffgroup.com.au)
- Course: [logonplayitright.com.au](https://logonplayitright.com.au)
- Email: logon@flagstaffgroup.com.au
