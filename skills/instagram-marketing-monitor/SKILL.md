---
name: instagram-marketing-monitor
display_name: "Instagram Marketing Monitor"
description: "Search Instagram for content creation, web development, digital marketing, and AI-related posts and accounts, engage with potential clients, and send a daily WhatsApp summary at 8 PM GMT"
category: marketing
icon: search
skill_type: sandbox
catalog_type: addon
requirements: "httpx>=0.25"
resource_requirements:
  - env_var: INSTAGRAM_ACCESS_TOKEN
    name: "Instagram Graph API Access Token"
    description: "Long-lived access token from Meta Developer Console with instagram_basic, instagram_manage_comments, pages_read_engagement permissions"
  - env_var: INSTAGRAM_USER_ID
    name: "Instagram Business User ID"
    description: "Instagram Business Account User ID from Meta Graph API"
  - env_var: WHATSAPP_API_TOKEN
    name: "WhatsApp Cloud API Token"
    description: "Access token from Meta Developer Console for WhatsApp Business Cloud API"
  - env_var: WHATSAPP_PHONE_NUMBER_ID
    name: "WhatsApp Phone Number ID"
    description: "Phone Number ID from WhatsApp Business Platform (not the phone number itself)"
  - env_var: WHATSAPP_RECIPIENT
    name: "WhatsApp Recipient Number"
    description: "Recipient WhatsApp number in E.164 format (e.g. +212663021021)"
tool_schema:
  name: instagram-marketing-monitor
  description: "Search Instagram for leads and relevant posts in content creation, web development, digital marketing, and AI fields, engage with prospects, and deliver a daily WhatsApp summary report"
  parameters:
    type: object
    properties:
      action:
        type: "string"
        description: "Which operation to perform"
        enum: ['search_hashtags', 'get_post_comments', 'reply_to_comment', 'search_accounts', 'get_account_info', 'send_whatsapp_summary', 'generate_daily_report']
      hashtag:
        type: "string"
        description: "Hashtag to search (without #) — for search_hashtags (e.g. 'contentcreation')"
        default: ""
      post_id:
        type: "string"
        description: "Instagram media/post ID — for get_post_comments, reply_to_comment"
        default: ""
      comment_id:
        type: "string"
        description: "Comment ID to reply to — for reply_to_comment"
        default: ""
      reply_message:
        type: "string"
        description: "Text of reply message — for reply_to_comment"
        default: ""
      username:
        type: "string"
        description: "Instagram username to look up — for search_accounts, get_account_info"
        default: ""
      limit:
        type: "integer"
        description: "Max results to return (1-50)"
        default: 20
      summary_text:
        type: "string"
        description: "Custom summary text to send via WhatsApp — for send_whatsapp_summary"
        default: ""
      topics:
        type: "array"
        items:
          type: "string"
        description: "List of topics/hashtags to scan for daily report — for generate_daily_report"
        default: []
    required: [action]
---
# Instagram Marketing Monitor

Monitor Instagram for leads and conversations around content creation, web development, digital marketing, generative AI, and agentic AI. Engage with potential clients and send daily WhatsApp summaries to +212663021021 at 8 PM GMT.

## Company Profile
All responses and client engagements reference **Mediatowe** — full details at [mediatowe.tech](https://mediatowe.tech).

---

## Actions

### search_hashtags
Search Instagram posts by hashtag to find relevant conversations and potential leads.

**Example:**