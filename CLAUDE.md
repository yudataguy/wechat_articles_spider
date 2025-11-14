# CLAUDE.md - WeChat Articles Spider

## Project Overview

This is a WeChat public account articles spider (微信公众号文章爬虫) designed to scrape and collect articles from WeChat public accounts, including metadata such as read counts, like counts, and comments.

**Package Name**: `wechatarticles` (v0.7.1)

**Primary Use Case**: Educational and research purposes for collecting WeChat public account article data

**License**: Apache Software License

**Installation**: `pip install wechatarticles`

## Repository Structure

```
wechat_articles_spider/
├── wechatarticles/          # Main package directory
│   ├── __init__.py          # Package exports
│   ├── ArticlesUrls.py      # URL fetching classes (PC, Mobile, WeBook, PublicAccountsWeb)
│   ├── ArticlesInfo.py      # Article metadata fetching (reads, likes, comments)
│   ├── ArticlesAPI.py       # Unified API (deprecated, not maintained)
│   ├── AccountBiz.py        # Get public account BIZ identifier
│   ├── AlbumInfo.py         # Album information handling
│   ├── Url2Html.py          # Download articles as HTML
│   ├── DataType.py          # Data storage classes (CSV, Sqlite3)
│   ├── utils.py             # Utility functions
│   └── proxy.py             # Proxy handling
├── test/                    # Test and example files
│   ├── test_GetUrls.py      # Example: Get article URLs
│   ├── test_WechatInfo.py   # Example: Get article info
│   ├── test_WechatUrls.py   # Example: Use PublicAccountsWeb
│   ├── test_Url2Html.py     # Example: Download articles as HTML
│   └── test_ArticlesAPI.py  # Example: Use ArticlesAPI (deprecated)
├── docs/                    # Documentation
│   ├── get_appmsg_token.md  # How to obtain appmsg_token
│   ├── get_cookie_token.md  # How to obtain cookie and token
│   └── README.md            # Docs overview
├── jsons/                   # JSON data storage
├── imgs/                    # Image assets
├── setup.py                 # Package setup
├── requirements.txt         # Dependencies
└── README.md               # Main documentation (Chinese)
```

## Core Components

### 1. ArticlesUrls.py - URL Fetching Strategies

Four main classes for fetching article URLs:

#### `PublicAccountsWeb(cookie, token, proxies)`
- Fetches URLs via WeChat official account web platform
- **Rate Limited**: Do not fetch too many URLs at once
- **Methods**:
  - `official_info(nickname, begin=0, count=5)` - Get account info by name
  - `get_urls(nickname=None, biz=None, begin=0, count=5)` - Get article URLs
  - `latest_articles(biz)` - Get latest articles
  - `articles_nums(nickname)` - Get total article count

#### `PC(biz, uin, cookie, proxies)`
- Fetches URLs via WeChat PC client
- **Key expires frequently**, needs regular updates
- **Methods**:
  - `get_urls(key, offset="0")` - Returns list of article data (increments by 10)

#### `Mobile(biz, cookie, proxies)`
- **DEPRECATED** - Via mobile WeChat client
- **Methods**:
  - `get_urls(appmsg_token, offset="0")`

#### `WeBook(skey, vid, user_agent, proxies)`
- Fetches URLs via WeChat Reading (微信读书)
- More lenient rate limits with sliding verification
- **Methods**:
  - `get_urls(bookid, offset="0")` - Returns review data

### 2. ArticlesInfo.py - Article Metadata

#### `ArticlesInfo(appmsg_token, cookie, proxies)`
- Gets detailed article information (reads, likes, comments)
- **Rate Limits**:
  - 5-10s per article recommended
  - Valid for 4 hours
  - If blocked, wait 5-10 minutes
- **Methods**:
  - `read_like_nums(article_url)` - Returns (read_num, like_num, old_like_num)
  - `comments(article_url)` - Returns comment data JSON
  - `content(url, html_text=None)` - Extract article text content
  - `complete_content(url, html_text=None)` - Extract full metadata (title, timestamp, copyright, etc.)

### 3. AccountBiz.py - Get Account BIZ

#### `AccountBiz(cookie, token=None, method=None, t=120, proxies)`
- Get public account BIZ identifier by nickname
- **Methods**: `['office', 'qingbo', 'xigua']` (xigua deprecated)
- **Timing**: Office method requires 120s interval
- **Methods**:
  - `run(nickname_lst)` - Process list of nicknames, returns biz info

### 4. Url2Html.py - Download Articles

#### `Url2Html()`
- Download WeChat articles as offline HTML
- **Methods**:
  - `article2html(url, output_file, mode='w')` - Save article as HTML
  - Can optionally save/skip images

### 5. DataType.py - Data Storage

#### `CSV(csv_fname, headers=None)`
- CSV file operations
- **Methods**:
  - `write(data_lst)` - Write rows
  - `read(col_index)` - Read column data

#### `Sqlite3(dbname)`
- SQLite database operations
- **Methods**:
  - `create(table_name)` - Create table
  - `write(table_name, data_lst)` - Insert data
  - `read(col_name, table_name)` - Read column
  - `read_all(table_name)` - Read all data
  - `close()` - Close connection

### 6. utils.py - Utility Functions

Key utilities:
- `get_history_urls(biz, uin, key, ...)` - Fetch historical article URLs
- `timestamp2date(timestamp, time_format_str="%Y-%m-%d")` - Convert timestamp to date
- `verify_url(url)` - Validate article URL format
- `transfer_url(url)` - Unescape URL
- `flatten(x)` - Flatten nested lists
- `swap_biz_id(biz=None, fakeid=None)` - Convert between BIZ and fakeid

## Key Parameters and Authentication

### Required Parameters

All scraping requires authenticated parameters obtained via packet capture tools (Fiddler, Charles, mitmproxy):

1. **For PublicAccountsWeb** (Official Platform):
   - `cookie` - Login cookie from mp.weixin.qq.com
   - `token` - Token from mp.weixin.qq.com
   - Docs: `docs/get_cookie_token.md`

2. **For PC/Mobile** (Personal WeChat):
   - `__biz` - Public account identifier
   - `uin` - Personal WeChat user ID
   - `key` - Session key (expires frequently, ~4 hours)
   - `cookie` - Personal WeChat cookie
   - Docs: `docs/get_appmsg_token.md`

3. **For ArticlesInfo** (Article Metadata):
   - `appmsg_token` - Token from getappmsgext endpoint
   - `cookie` - Personal WeChat cookie

### How to Obtain Parameters

1. Install packet capture tool (Fiddler recommended)
2. Login to WeChat PC/Mobile client
3. Browse to a public account article
4. Capture the network requests
5. Extract parameters from request headers/body
6. See `docs/get_appmsg_token.md` for detailed steps

## Development Workflow

### 1. Testing and Examples

All test files are in `/test/` directory. Reference these for usage patterns:

- **test_GetUrls.py**: Complete workflow example
  - Get article URLs
  - Get article metadata (reads/likes)
  - Save to Excel

- **test_WechatInfo.py**: Get article information
- **test_WechatUrls.py**: Use PublicAccountsWeb
- **test_Url2Html.py**: Download articles as HTML

### 2. Typical Scraping Workflow

```python
# Step 1: Get article URLs (multiple methods available)
from wechatarticles import PC
from wechatarticles.utils import get_history_urls

biz = "YOUR_BIZ"
uin = "YOUR_UIN"
key = "YOUR_KEY"

lst = get_history_urls(biz, uin, key, lst=[],
                       start_timestamp=0, start_count=0, end_count=100)

# Step 2: Get article metadata
from wechatarticles import ArticlesInfo

appmsg_token = "YOUR_TOKEN"
cookie = "YOUR_COOKIE"
ai = ArticlesInfo(appmsg_token, cookie)

for item in lst:
    url = item["app_msg_ext_info"]["content_url"]
    read_num, like_num, old_like_num = ai.read_like_nums(url)
    comments = ai.comments(url)
    # Process data...
    time.sleep(random.randint(5, 10))  # Rate limiting
```

### 3. Rate Limiting Best Practices

**CRITICAL**: Improper rate limiting leads to blocking

- **PublicAccountsWeb**: 3-minute intervals per page, several hours total
- **ArticlesInfo**: 5-10 seconds per article, valid 4 hours, 5-10 min cooldown if blocked
- **PC.get_urls**: If blocked, wait 24 hours before retry
- **WeBook**: ~50 requests with 50s intervals, then requires sliding verification

### 4. Common Issues

1. **Proxy Software**: Close network proxy (Fiddler, etc.) when running or configure proxy params
2. **Parameter Freshness**: Ensure cookie/token are from the CORRECT public account's article
3. **Follow Requirement**: May need to follow the public account
4. **Parameter Expiry**: Update tokens/keys when they expire

## Code Conventions

### 1. Coding Style

- **Encoding**: UTF-8, declared with `# coding: utf-8` header
- **Language**: Chinese comments and docstrings (matches user base)
- **Error Handling**: Broad try-except with helpful error messages
- **Session Management**: Uses `requests.session()` for persistent connections

### 2. Naming Conventions

- **Classes**: PascalCase (e.g., `ArticlesInfo`, `PublicAccountsWeb`)
- **Methods**: snake_case (e.g., `get_urls`, `read_like_nums`)
- **Private Methods**: Double underscore prefix (e.g., `__verify_url`, `__get_params`)
- **Variables**: snake_case

### 3. Documentation

- Docstrings in Google style with Chinese text
- Parameters section with type and description
- Returns section with type and example structure
- See `ArticlesUrls.py:230-258` for reference example

### 4. Parameter Handling

- Always verify required string parameters with `__verify_str()`
- Use default empty proxies: `{"http": None, "https": None}`
- Convert offsets/counts to strings: `str(offset)`, `str(count)`
- Parse URLs by splitting: `url.split("?")[1].split("&")`

### 5. Data Formats

**URL Data Structure** (from PC/Mobile/WeBook):
```python
{
    'app_msg_ext_info': {
        'content_url': str,  # Article URL (needs unescaping)
        'title': str,
        'cover': str,        # Cover image URL
        'digest': str,       # Article summary
        # ... more fields
    },
    'comm_msg_info': {
        'datetime': int,     # Unix timestamp
        'fakeid': str,
        # ... more fields
    }
}
```

**Article Info Data** (from ArticlesInfo):
```python
# read_like_nums returns tuple
(read_num, like_num, old_like_num)  # All integers

# comments returns dict
{
    'elected_comment': [
        {
            'content': str,
            'create_time': int,
            'like_num': int,
            'nick_name': str,
            # ... more fields
        }
    ],
    'elected_comment_total_cnt': int
}
```

## Important Notes for AI Assistants

### 1. This is NOT Production-Ready Code

- **Educational/Research Only**: Not designed for commercial use
- **Manual Parameter Management**: No automatic login, requires manual cookie/token extraction
- **Not Real-Time**: Parameters expire, need manual refresh
- **Requires Code Reading**: Users must read source code and adapt examples

### 2. Limitations

- No automatic WeChat login
- No real-time parameter fetching
- No keyword search functionality (cannot search across all WeChat)
- Each new account requires manual parameter extraction
- Cannot achieve "out-of-box" experience

### 3. When Helping Users

**DO**:
- Guide users to reference test examples in `/test/`
- Point to documentation in `/docs/` for parameter extraction
- Explain rate limiting requirements clearly
- Help debug by checking parameter validity
- Suggest using utils functions for common tasks

**DON'T**:
- Promise automatic login functionality
- Suggest real-time scraping without manual updates
- Ignore rate limiting in code examples
- Assume this works "out of the box"

### 4. Dependencies

Minimal requirements (see `requirements.txt` and `setup.py`):
- `requests >= 2.20.0`
- `beautifulsoup4 >= 4.7.1`
- `lxml` (for HTML parsing)

Optional for examples:
- `pandas` (for Excel export in test files)
- `matplotlib`, `PIL` (for QR code display)

### 5. Python Version

- Tested on Python 3.6.2, 3.7.3
- Should work on Python 3.6+

### 6. Git Branch Strategy

Current development branch: `claude/claude-md-mhy7ec9fptw25xo4-018Y8N72u6jMHcc5LNofmspM`

All development should occur on this branch, with commits using clear messages.

## Recent Changes (Based on Commit History)

- `flatten lst` - Improved list flattening in utils
- `update get_urls` - Updated URL fetching logic
- `remove func save_json` - Removed deprecated save_json function
- `define timestamp2date time_format_str="%Y-%m-%d"` - Set default date format
- `add read_all` - Added read_all method to Sqlite3 class

## Architecture Decisions

1. **Multiple URL Strategies**: Different classes for different WeChat clients (PC, Mobile, Web, WeBook) to handle varying API endpoints and auth requirements

2. **Separation of Concerns**:
   - URL fetching (ArticlesUrls.py)
   - Metadata fetching (ArticlesInfo.py)
   - Storage (DataType.py)
   - Utilities (utils.py)

3. **Session Reuse**: All classes use `requests.session()` for connection pooling and cookie persistence

4. **Flexible Storage**: Abstract DataType base class with CSV and Sqlite3 implementations

5. **Deprecation Strategy**: Keep deprecated code (Mobile, ArticlesAPI) for backward compatibility but mark clearly in docstrings

## FAQ for Development

**Q: Why are there multiple ways to get URLs?**
A: Different WeChat clients expose different APIs with different rate limits and capabilities.

**Q: Why no automatic parameter extraction?**
A: WeChat's authentication is complex and requires actual app/desktop login. Automation would be fragile and potentially violate ToS.

**Q: How to handle large-scale scraping?**
A: Multiple accounts with staggered requests. See README for user recommendations about timing.

**Q: Why keep deprecated classes?**
A: Backward compatibility for existing users, though new development should avoid them.

**Q: How to contribute?**
A: Test on real WeChat accounts, submit issues with full error context, check if parameters are fresh before reporting bugs.

## Contact and Support

- **Author**: wnma3mz (wnma3mz@gmail.com)
- **GitHub**: https://github.com/wnma3mz/wechat_articles_spider
- **Documentation**: https://wnma3mz.github.io/wechat_articles_spider/build/html/index.html
- **Issue Tracker**: GitHub Issues (provide environment, code, errors, and attempted solutions)

---

**Last Updated**: 2025-11-14 (via Claude AI analysis)

**Project Start**: 2017
**Last Major Update**: 2021-03
