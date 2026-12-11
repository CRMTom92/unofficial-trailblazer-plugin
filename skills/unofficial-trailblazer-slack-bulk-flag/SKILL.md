---
name: "unofficial-trailblazer-slack-bulk-flag"
description: "Unofficial, community-made skill, not affiliated with Salesforce or Slack. Flags every message in the current search results in the Trailblazer Community Slack (trailblazers.enterprise.slack.com) to Content Admins with a given reason (e.g. Promotional Content), using Claude in Chrome. Use when the user asks to report, flag or clean up spam or promotional posts found through a Slack search."
---

# Bulk flag Trailblazer Community Slack search results (unofficial)

Unofficial, community-made skill. Not created, endorsed or supported by Salesforce or Slack.

Use when the user has a search open in the Trailblazer Community Slack (`trailblazers.enterprise.slack.com`) in Chrome, usually a spammer's posts (e.g. `from:@Name keyword`), and asks to report or flag all the results.

This skill is built for that workspace. The steps were written and tested there, and its search sidebar includes Trailhead results. If the open tab is a different workspace, tell the user and ask before going on, as the steps may not work there.

## Inputs
- A Chrome tab on `trailblazers.enterprise.slack.com` with the search results already open (work in that tab).
- The flag reason. Default: `Promotional Content`.

## Steps

1. **Check the results and confirm with the user before reporting anything.** Take a screenshot and check the tab's URL is on `trailblazers.enterprise.slack.com`. Note the Messages count, check the results match what the user described (same sender, same kind of content), and note which channels they're in, including any that are archived (shown as "(archived)" next to the channel name), as these can't be flagged (see Notes). Then use AskUserQuestion to show a summary: sender, search term, number of messages, the channels they're in, which are archived and will be skipped, the flag reason, and anything that looks off. Offer options: "Flag all (Recommended)", "Change the reason" and "Cancel". Don't flag any message until the user picks an option that says to go ahead. If AskUserQuestion isn't available, ask in plain text and wait for a clear yes. This applies even when the user's original request already said to report the posts.
2. **Only flag messages.** Ignore other tabs in the search sidebar, such as Trailhead (trails and badges, not posts), Files, People and Channels unless the user says otherwise.
3. **Install the helper functions** with the JavaScript tool:

```js
const sleep=ms=>new Promise(r=>setTimeout(r,ms));
window.__done=window.__done||{};
window.__key=r=>(r.querySelector('[data-qa="search_result_channel_name"]')?.innerText||'')+'|'+(r.querySelector('[data-qa="search_message_header"]')?.innerText.replace(/\s+/g,' ').slice(-40)||'')+'|'+(r.querySelector('[data-qa="message-text"]')?.innerText.slice(0,40)||'');
window.__flagOne=async function(r,reason){
 const sleep=ms=>new Promise(x=>setTimeout(x,ms));
 r.scrollIntoView({block:'center'}); await sleep(400);
 const t=r.querySelector('[data-qa="message-text"]')||r; const rc=t.getBoundingClientRect();
 const o={bubbles:true,clientX:rc.x+20,clientY:rc.y+5};
 ['pointerover','pointerenter','mouseover','mouseenter','pointermove','mousemove'].forEach(ty=>t.dispatchEvent(new (ty.startsWith('pointer')?PointerEvent:MouseEvent)(ty,o)));
 await sleep(400);
 const rr=r.getBoundingClientRect();
 const btn=[...document.querySelectorAll('[data-qa="more_message_actions"]')].find(b=>{const y=b.getBoundingClientRect().y;return y>=rr.y-5&&y<=rr.bottom});
 if(!btn) return 'no button';
 btn.click(); await sleep(600);
 const item=document.querySelector('[data-qa="flag_message"]');
 if(!item){document.body.dispatchEvent(new KeyboardEvent('keydown',{key:'Escape',bubbles:true}));return 'no flag item';}
 item.click(); await sleep(800);
 const d=[...document.querySelectorAll('[role="dialog"]')].find(d=>/Flag this message/.test(d.innerText));
 const ta=d?.querySelector('textarea'); if(!ta) return 'no textarea';
 ta.focus(); Object.getOwnPropertyDescriptor(HTMLTextAreaElement.prototype,'value').set.call(ta,reason); ta.dispatchEvent(new Event('input',{bubbles:true}));
 await sleep(300);
 document.querySelector('[data-qa="flag_message_dialog__submit_btn"]').click(); await sleep(900);
 const c=document.querySelector('[data-qa="modal_speed_bump_continue"]'); if(!c) return 'no confirm';
 c.click(); await sleep(2500);
 const ok=/Message has been flagged/.test(document.body.innerText);
 document.querySelector('[data-qa="sk_close_modal_button"]')?.click(); await sleep(500);
 return ok?'flagged':'unconfirmed';
};
window.__runPage=async function(reason){
 window.__pageDone=false;
 for(let i=0;i<30;i++){
  const r=[...document.querySelectorAll('[data-qa="search_result"]')].find(x=>!window.__done[window.__key(x)]);
  if(!r) break;
  const k=window.__key(r); let out; try{out=await window.__flagOne(r,reason);}catch(e){out='error '+e.message}
  window.__done[k]=out;
 }
 window.__pageDone=true;
};
```

4. **Run one page at a time, in the background.** Start it without awaiting, because a long awaited run times out the tool:

```js
window.__runPage('Promotional Content'); 'started'
```

5. **Poll progress** every ~30 seconds until `pageDone` is true:

```js
await new Promise(r=>setTimeout(r,28000)); const v=Object.values(window.__done); JSON.stringify({pageDone:window.__pageDone,total:v.length,counts:v.reduce((a,x)=>(a[x]=(a[x]||0)+1,a),{})})
```

6. **Next page.** Results are paginated (about 20 per page). Click `[data-qa="c-pagination_page_btn_N"]` for the next page number, wait ~3 seconds, then run step 4 again. Repeat until every page is done and the total matches the Messages count.
7. **Report back** to the user briefly: how many were confirmed flagged, how many were not, and anything skipped (including archived-channel messages).
8. **Point to the issue tracker on failures.** If any messages ended as anything other than `flagged` (apart from archived-channel skips), tell the user they can report it at https://github.com/CRMTom92/unofficial-trailblazer-slack-bulk-flag/issues/new?template=bug_report.yml with the result counts and the step that failed. Remind them issues are public, so they should not include usernames, message text, channel names or screenshots.

## What counts as success
- A flag only counts as done if Slack shows the "Message has been flagged" confirmation AND the user gets a Slackbot message for that report.
- Anything else (`unconfirmed`, no confirmation seen, no Slackbot message) means NOT flagged. Don't report it as probably done.
- If a run ends with all or most results `unconfirmed`, stop and tell the user it failed rather than assuming it went through.

## Notes and gotchas
- The More actions button only appears on hover, so the script fakes hover events and picks the button that sits inside that result's bounding box.
- Flagging is a two-step submit: the dialog's Submit (`flag_message_dialog__submit_btn`), then a confirm popup that is not a `role=dialog` (`modal_speed_bump_continue`).
- `unconfirmed` means every click ran but the success message wasn't seen. Treat it as a failure, not a likely success. Slack doesn't show whether a message is already flagged, so ask the user before re-flagging (they can check for Slackbot messages to see which went through).
- **Channel membership:** flagging can fail for every message when the user isn't a member of the channel the message is in. Before starting, check the user is a member of each channel in the results, or ask them to join.
- **Typing the reason:** the reliable method is to type the reason with real keystrokes (click the textarea, type, then click Submit and the confirm button), and check Slack's confirmation after each message. Setting the textarea value through JavaScript may not register with Slack, leaving Submit inactive. If the scripted run returns `unconfirmed`, switch to: JavaScript to open the flag dialog for result N, then real click, type, Submit, confirm, and check for "Message has been flagged".
- **Archived channels can't be flagged.** Slack returns "Sorry, something went wrong. Try again?" on Submit and retrying doesn't help. Skip those messages and tell the user workspace admins need to remove them directly.
- If `__done` is lost (page reload), results already flagged will be flagged again. Avoid reloading mid-run.
- If a script returns `no button`, `no flag item` or `no textarea`, take a screenshot and do that one by hand.
- Suggest the user also reports the account itself to workspace admins when one person posted everything.