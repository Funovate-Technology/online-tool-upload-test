# Which online tools upload your files? Test data, December 2026

We gave 45 free online tool pages a test file and measured what left the browser. Each page was tried in Chrome on a Mac and in an emulated iPhone 15. Three pages of our own went through the same test and are marked `is_publisher_tool = true`.

We make NeverUpload, which offers free tools that don't upload files, so we have a side in this. The method is below so you can repeat it.

- 23 pages sent the whole file, 15 of them as soon as the file was picked
- 17 finished the job and we saw no upload
- 1 behaved differently on the phone, 1 sent only a small copy, 3 couldn't be tested

These counts leave out our own three pages. The write-up: https://neverupload.ai/blog/which-online-tools-upload-your-files

## The file

`data.csv` has one row per page and device, 96 rows: 90 for the 45 pages and 6 for ours. Unfinished tests are included, with the reason. If a page finished on only one device, the counts above use that device.

| Column | What it holds |
|---|---|
| `tool_page_id` | A short name for the page. The same tool can have more than one page |
| `tool_name`, `task`, `page_url` | What was tested |
| `is_publisher_tool` | `true` for our own pages |
| `device` | `desktop_chrome` or `emulated_iphone15` |
| `tested_date` | Date in Japan |
| `file_type`, `file_size_bytes` | The test file for that run |
| `outcome` | `full_file_sent`, `reduced_copy_sent`, `no_upload_observed` or `not_completed` |
| `upload_trigger` | `on_pick`: the upload started when we chose the file. `on_click`: it started when we pressed the button that does the work |
| `destination_host` | The host that received the most bytes |
| `bytes_sent`, `bytes_basis` | How much that host received, and how we measured it |
| `not_completed_reason`, `notes` | Plain text |

`bytes_sent` was measured in different ways. `proxy_total` counts everything sent to that host through a local proxy. `request_body` and `page_progress` cover the upload itself. Don't compare them directly.

A row can say `no_upload_observed` and still show a host. That is other traffic, such as analytics, and far smaller than the file. The notes say what we know about it. An empty host means nothing reached 15 KB, or that we didn't record it.

## What it can't show

- In the December 18 tests, hosts that received less than 15 KB in a stage of the test (after picking the file, after starting the job) weren't recorded, and we kept the top five hosts for each stage. A very small thumbnail could be missed.
- We can't see what a page does after we stop watching, or what a company does with a file.
- "Emulated iPhone 15" isn't a real phone.
- Each result is for that page on that date. Other tools on the same site may work differently, and pages change.

## How we tested

Test files were made for this test. The December 18 runs used a new file every time. We didn't sign in or pay. Dates are December 17 to 19, 2026.

1. Open the page and choose the file. In the December 18 runs we then waited 20 seconds without clicking.
2. Press the button that does the work, such as Trim or Save.
3. Compare the bytes sent to each host with the size of the file.

## Use it

CC BY 4.0. Use it for anything, and credit the source:

> Data: [NeverUpload, Which Online Tools Upload Your Files?](https://neverupload.ai/blog/which-online-tools-upload-your-files) (December 2026), CC BY 4.0

A plain-text credit is fine where links don't work.

## Corrections

If a tool has changed or a row is wrong, open an issue or write to hello@neverupload.ai. We'll test it again and update the row.
