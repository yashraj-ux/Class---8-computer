<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Class 8 Computer Science - HTML Programs</title>
    <style>
        :root {
            --bg-color: #0f172a;
            --card-bg: #1e293b;
            --text-main: #f8fafc;
            --text-muted: #94a3b8;
            --accent-color: #38bdf8;
            --code-bg: #0f172a;
            --border-color: #334155;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-main);
            line-height: 1.6;
            padding: 20px;
        }

        header {
            text-align: center;
            margin-bottom: 30px;
            padding: 20px;
            background: var(--card-bg);
            border-radius: 12px;
            border: 1px solid var(--border-color);
        }

        header h1 {
            color: var(--accent-color);
            font-size: 2rem;
            margin-bottom: 8px;
        }

        header p {
            color: var(--text-muted);
        }

        /* Table of Contents / Index */
        .index-nav {
            background: var(--card-bg);
            padding: 20px;
            border-radius: 12px;
            border: 1px solid var(--border-color);
            margin-bottom: 30px;
        }

        .index-nav h2 {
            font-size: 1.2rem;
            color: var(--accent-color);
            margin-bottom: 12px;
        }

        .index-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
            gap: 10px;
        }

        .index-grid a {
            color: var(--text-main);
            text-decoration: none;
            background: var(--border-color);
            padding: 8px 12px;
            border-radius: 6px;
            font-size: 0.9rem;
            transition: all 0.2s ease;
            display: flex;
            justify-content: space-between;
        }

        .index-grid a:hover {
            background: var(--accent-color);
            color: #000;
            font-weight: bold;
        }

        /* Code Cards */
        .card {
            background: var(--card-bg);
            border-radius: 12px;
            border: 1px solid var(--border-color);
            margin-bottom: 30px;
            overflow: hidden;
            box-shadow: 0 4px 15px rgba(0,0,0,0.3);
        }

        .card-header {
            padding: 15px 20px;
            background: #253346;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid var(--border-color);
        }

        .card-title {
            font-size: 1.1rem;
            font-weight: 600;
            color: var(--text-main);
        }

        .badge-pg {
            background: var(--accent-color);
            color: #000;
            padding: 3px 10px;
            border-radius: 20px;
            font-weight: bold;
            font-size: 0.8rem;
        }

        .card-body {
            padding: 20px;
        }

        .code-container {
            position: relative;
            margin-top: 15px;
        }

        pre {
            background-color: var(--code-bg);
            padding: 15px;
            border-radius: 8px;
            overflow-x: auto;
            border: 1px solid var(--border-color);
            font-family: 'Consolas', 'Courier New', monospace;
            color: #e2e8f0;
            font-size: 0.95rem;
        }

        .copy-btn {
            position: absolute;
            top: 10px;
            right: 10px;
            background: var(--accent-color);
            color: #000;
            border: none;
            padding: 6px 12px;
            border-radius: 4px;
            cursor: pointer;
            font-weight: bold;
            font-size: 0.8rem;
            transition: opacity 0.2s;
        }

        .copy-btn:hover {
            opacity: 0.8;
        }

        /* Live Preview Styling Inside Cards */
        .preview-box {
            background: #ffffff;
            color: #000;
            padding: 15px;
            border-radius: 8px;
            margin-top: 15px;
        }

        .preview-box h4 {
            color: #64748b;
            font-size: 0.8rem;
            text-transform: uppercase;
            letter-spacing: 1px;
            margin-bottom: 10px;
            border-bottom: 1px solid #e2e8f0;
            padding-bottom: 4px;
        }

        /* Output HTML Styling overrides */
        .preview-box table {
            border-collapse: collapse;
        }
    </style>
</head>
<body>

    <header>
        <h1>Class 8 Computer Science - HTML Codes</h1>
        <p>Complete repository of HTML programs organized page-by-page</p>
    </header>

    <!-- Index Navigation -->
    <div class="index-nav">
        <h2>Quick Navigation (Page Nos)</h2>
        <div class="index-grid">
            <a href="#pg56">Ordered List <span>Pg 56</span></a>
            <a href="#pg57">Alphabet List <span>Pg 57</span></a>
            <a href="#pg58">Tag Nesting <span>Pg 58</span></a>
            <a href="#pg59">Nested List 1 <span>Pg 59</span></a>
            <a href="#pg60">Nested List 2 <span>Pg 60</span></a>
            <a href="#pg62">Table & Caption <span>Pg 62</span></a>
            <a href="#pg63">Table Row & Head <span>Pg 63</span></a>
            <a href="#pg64">Table Data <span>Pg 64</span></a>
            <a href="#pg68">Table Border <span>Pg 68</span></a>
            <a href="#pg69">Cellpadding <span>Pg 69</span></a>
            <a href="#pg70">Cellspacing <span>Pg 70</span></a>
            <a href="#pg71">Width & Height <span>Pg 71</span></a>
        </div>
    </div>

    <!-- PG 56 -->
    <div class="card" id="pg56">
        <div class="card-header">
            <span class="card-title">1. Attributes of Ordered List</span>
            <span class="badge-pg">Page 56</span>
        </div>
        <div class="card-body">
            <div class="code-container">
                <button class="copy-btn" onclick="copyCode(this)">Copy Code</button>
                <pre><code>&lt;html&gt;
&lt;head&gt;
    &lt;title&gt;Ordered List&lt;/title&gt;
&lt;/head&gt;
&lt;body&gt;
    &lt;ol&gt;
        &lt;li&gt;Apples&lt;/li&gt;
        &lt;li&gt;Oranges&lt;/li&gt;
    &lt;/ol&gt;

    &lt;ol type="I"&gt;
        &lt;li&gt;Apples&lt;/li&gt;
        &lt;li&gt;Oranges&lt;/li&gt;
    &lt;/ol&gt;

    &lt;ol type="i"&gt;
        &lt;li&gt;Apples&lt;/li&gt;
        &lt;li&gt;Oranges&lt;/li&gt;
    &lt;/ol&gt;

    &lt;ol type="a" start="5"&gt;
        &lt;li&gt;Apples&lt;/li&gt;
        &lt;li&gt;Oranges&lt;/li&gt;
    &lt;/ol&gt;

    &lt;ol start="1001"&gt;
        &lt;li&gt;Apples&lt;/li&gt;
        &lt;li&gt;Oranges&lt;/li&gt;
    &lt;/ol&gt;
&lt;/body&gt;
&lt;/html&gt;</code></pre>
            </div>
        </div>
    </div>

    <!-- PG 57 -->
    <div class="card" id="pg57">
        <div class="card-header">
            <span class="card-title">2. Ordered List (Upper Case Type)</span>
            <span class="badge-pg">Page 57</span>
        </div>
        <div class="card-body">
            <div class="code-container">
                <button class="copy-btn" onclick="copyCode(this)">Copy Code</button>
                <pre><code>&lt;html&gt;
&lt;head&gt;
    &lt;title&gt;Ordered List Type A&lt;/title&gt;
&lt;/head&gt;
&lt;body&gt;
    &lt;ol type="A"&gt;
        &lt;li&gt;Apples&lt;/li&gt;
        &lt;li&gt;Oranges&lt;/li&gt;
    &lt;/ol&gt;
&lt;/body&gt;
&lt;/html&gt;</code></pre>
            </div>
        </div>
    </div>

    <!-- PG 58 -->
    <div class="card" id="pg58">
        <div class="card-header">
            <span class="card-title">3. Understanding Nesting</span>
            <span class="badge-pg">Page 58</span>
        </div>
        <div class="card-body">
            <div class="code-container">
                <button class="copy-btn" onclick="copyCode(this)">Copy Code</button>
                <pre><code>&lt;html&gt;
&lt;head&gt;
    &lt;title&gt;Understanding Nesting&lt;/title&gt;
&lt;/head&gt;
&lt;body&gt;
    &lt;h3&gt;3-D Printing's Next Act: Nerve Regeneration&lt;/h3&gt;
    &lt;p&gt;Researchers demonstrate customized implants that help injured nerves regenerate in rats. Bridging the gap between the ends of a torn nerve is the latest. Additive manufacturing, or 3-D printing, makes it possible to build more customized biomedical implants, and has become a popular way to make dental implants and even windpipes.&lt;/p&gt;
&lt;/body&gt;
&lt;/html&gt;</code></pre>
            </div>
        </div>
    </div>

    <!-- PG 59 -->
    <div class="card" id="pg59">
        <div class="card-header">
            <span class="card-title">4. Nested Lists (Cities & Monuments)</span>
            <span class="badge-pg">Page 59</span>
        </div>
        <div class="card-body">
            <div class="code-container">
                <button class="copy-btn" onclick="copyCode(this)">Copy Code</button>
                <pre><code>&lt;html&gt;
&lt;body&gt;
    &lt;h2&gt;A Nested List&lt;/h2&gt;
    &lt;ul&gt;
        &lt;li&gt;Delhi
            &lt;ul&gt;
                &lt;li&gt;Red Fort&lt;/li&gt;
                &lt;li&gt;Qutab Minar&lt;/li&gt;
            &lt;/ul&gt;
        &lt;/li&gt;
        &lt;li&gt;Mumbai
            &lt;ul&gt;
                &lt;li&gt;Gate Way of India&lt;/li&gt;
                &lt;li&gt;Chatrapati Shivaji Terminus&lt;/li&gt;
            &lt;/ul&gt;
        &lt;/li&gt;
    &lt;/ul&gt;
&lt;/body&gt;
&lt;/html&gt;</code></pre>
            </div>
        </div>
    </div>

    <!-- PG 60 -->
    <div class="card" id="pg60">
        <div class="card-header">
            <span class="card-title">5. Multi-Level Nested List (Electronics)</span>
            <span class="badge-pg">Page 60</span>
        </div>
        <div class="card-body">
            <div class="code-container">
                <button class="copy-btn" onclick="copyCode(this)">Copy Code</button>
                <pre><code>&lt;html&gt;
&lt;head&gt;
    &lt;title&gt;Electronics Hierarchy&lt;/title&gt;
&lt;/head&gt;
&lt;body&gt;
    &lt;ul&gt;
        &lt;li&gt;ELECTRONICS
            &lt;ul&gt;
                &lt;li&gt;LAPTOPS&lt;/li&gt;
                &lt;li&gt;MOBILES
                    &lt;ul&gt;
                        &lt;li&gt;APPLE&lt;/li&gt;
                        &lt;li&gt;NOKIA
                            &lt;ul&gt;
                                &lt;li&gt;ASHA&lt;/li&gt;
                                &lt;li&gt;LUMIA
                                    &lt;ul&gt;
                                        &lt;li&gt;LUMIA 520&lt;/li&gt;
                                        &lt;li&gt;LUMIA 720&lt;/li&gt;
                                    &lt;/ul&gt;
                                &lt;/li&gt;
                            &lt;/ul&gt;
                        &lt;/li&gt;
                    &lt;/ul&gt;
                &lt;/li&gt;
            &lt;/ul&gt;
        &lt;/li&gt;
    &lt;/ul&gt;
&lt;/body&gt;
&lt;/html&gt;</code></pre>
            </div>
        </div>
    </div>

    <!-- PG 62 -->
    <div class="card" id="pg62">
        <div class="card-header">
            <span class="card-title">6. Table Tag & Caption</span>
            <span class="badge-pg">Page 62</span>
        </div>
        <div class="card-body">
            <div class="code-container">
                <button class="copy-btn" onclick="copyCode(this)">Copy Code</button>
                <pre><code>&lt;html&gt;
&lt;head&gt;
    &lt;title&gt;HTML TABLE CAPTION&lt;/title&gt;
&lt;/head&gt;
&lt;body&gt;
    &lt;table&gt;
        &lt;caption&gt;THIS IS THE CAPTION&lt;/caption&gt;
    &lt;/table&gt;
&lt;/body&gt;
&lt;/html&gt;</code></pre>
            </div>
        </div>
    </div>

    <!-- PG 63 -->
    <div class="card" id="pg63">
        <div class="card-header">
            <span class="card-title">7. Table Row & Table Heading</span>
            <span class="badge-pg">Page 63</span>
        </div>
        <div class="card-body">
            <div class="code-container">
                <button class="copy-btn" onclick="copyCode(this)">Copy Code</button>
                <pre><code>&lt;html&gt;
&lt;head&gt;
    &lt;title&gt;HTML TABLE HEADER&lt;/title&gt;
&lt;/head&gt;
&lt;body&gt;
    &lt;table&gt;
        &lt;caption&gt;MY FIRST TABLE&lt;/caption&gt;
        &lt;tr&gt;
            &lt;th&gt;NAME&lt;/th&gt;
            &lt;th&gt;ROLL NO.&lt;/th&gt;
        &lt;/tr&gt;
    &lt;/table&gt;
&lt;/body&gt;
&lt;/html&gt;</code></pre>
            </div>
        </div>
    </div>

    <!-- PG 64 -->
    <div class="card" id="pg64">
        <div class="card-header">
            <span class="card-title">8. Table Data (&lt;td&gt; Tag)</span>
            <span class="badge-pg">Page 64</span>
        </div>
        <div class="card-body">
            <div class="code-container">
                <button class="copy-btn" onclick="copyCode(this)">Copy Code</button>
                <pre><code>&lt;html&gt;
&lt;head&gt;
    &lt;title&gt;HTML TABLE HEADER&lt;/title&gt;
&lt;/head&gt;
&lt;body&gt;
    &lt;table&gt;
        &lt;caption&gt;MY FIRST TABLE&lt;/caption&gt;
        &lt;tr&gt;
            &lt;th&gt;NAME&lt;/th&gt;
            &lt;th&gt;ROLL NO.&lt;/th&gt;
        &lt;/tr&gt;
        &lt;tr&gt;
            &lt;td&gt;DHEERAJ&lt;/td&gt;
            &lt;td&gt;5&lt;/td&gt;
        &lt;/tr&gt;
        &lt;tr&gt;
            &lt;td&gt;SHWETA&lt;/td&gt;
            &lt;td&gt;9&lt;/td&gt;
        &lt;/tr&gt;
    &lt;/table&gt;
&lt;/body&gt;
&lt;/html&gt;</code></pre>
            </div>
        </div>
    </div>

    <!-- PG 68 -->
    <div class="card" id="pg68">
        <div class="card-header">
            <span class="card-title">9. Table Border Attribute</span>
            <span class="badge-pg">Page 68</span>
        </div>
        <div class="card-body">
            <div class="code-container">
                <button class="copy-btn" onclick="copyCode(this)">Copy Code</button>
                <pre><code>&lt;html&gt;
&lt;head&gt;
    &lt;title&gt;HTML Table with border attribute&lt;/title&gt;
&lt;/head&gt;
&lt;body&gt;
    &lt;table border="1"&gt;
        &lt;tr&gt;
            &lt;td&gt;Row 1, Column 1&lt;/td&gt;
            &lt;td&gt;Row 1, Column 2&lt;/td&gt;
        &lt;/tr&gt;
        &lt;tr&gt;
            &lt;td&gt;Row 2, Column 1&lt;/td&gt;
            &lt;td&gt;Row 2, Column 2&lt;/td&gt;
        &lt;/tr&gt;
    &lt;/table&gt;
&lt;/body&gt;
&lt;/html&gt;</code></pre>
            </div>
        </div>
    </div>

    <!-- PG 69 -->
    <div class="card" id="pg69">
        <div class="card-header">
            <span class="card-title">10. Table Cellpadding Attribute</span>
            <span class="badge-pg">Page 69</span>
        </div>
        <div class="card-body">
            <div class="code-container">
                <button class="copy-btn" onclick="copyCode(this)">Copy Code</button>
                <pre><code>&lt;html&gt;
&lt;head&gt;
    &lt;title&gt;HTML Table Cellpadding&lt;/title&gt;
&lt;/head&gt;
&lt;body&gt;
    &lt;table border="1" cellpadding="5"&gt;
        &lt;tr&gt;
            &lt;th&gt;Name&lt;/th&gt;
            &lt;th&gt;Salary&lt;/th&gt;
        &lt;/tr&gt;
        &lt;tr&gt;
            &lt;td&gt;Ramesh Raman&lt;/td&gt;
            &lt;td&gt;5000&lt;/td&gt;
        &lt;/tr&gt;
        &lt;tr&gt;
            &lt;td&gt;Shabbir Hussein&lt;/td&gt;
            &lt;td&gt;7000&lt;/td&gt;
        &lt;/tr&gt;
    &lt;/table&gt;
&lt;/body&gt;
&lt;/html&gt;</code></pre>
            </div>
        </div>
    </div>

    <!-- PG 70 -->
    <div class="card" id="pg70">
        <div class="card-header">
            <span class="card-title">11. Table Cellspacing Attribute</span>
            <span class="badge-pg">Page 70</span>
        </div>
        <div class="card-body">
            <div class="code-container">
                <button class="copy-btn" onclick="copyCode(this)">Copy Code</button>
                <pre><code>&lt;html&gt;
&lt;head&gt;
    &lt;title&gt;HTML Table Cellspacing&lt;/title&gt;
&lt;/head&gt;
&lt;body&gt;
    &lt;table border="1" cellspacing="5"&gt;
        &lt;tr&gt;
            &lt;th&gt;Name&lt;/th&gt;
            &lt;th&gt;Salary&lt;/th&gt;
        &lt;/tr&gt;
        &lt;tr&gt;
            &lt;td&gt;Ramesh Kumar&lt;/td&gt;
            &lt;td&gt;50000&lt;/td&gt;
        &lt;/tr&gt;
        &lt;tr&gt;
            &lt;td&gt;Shahid Hussein&lt;/td&gt;
            &lt;td&gt;70000&lt;/td&gt;
        &lt;/tr&gt;
    &lt;/table&gt;
&lt;/body&gt;
&lt;/html&gt;</code></pre>
            </div>
        </div>
    </div>

    <!-- PG 71 -->
    <div class="card" id="pg71">
        <div class="card-header">
            <span class="card-title">12. Table Width & Height Attributes</span>
            <span class="badge-pg">Page 71</span>
        </div>
        <div class="card-body">
            <div class="code-container">
                <button class="copy-btn" onclick="copyCode(this)">Copy Code</button>
                <pre><code>&lt;html&gt;
&lt;head&gt;
    &lt;title&gt;HTML Table Width/Height&lt;/title&gt;
&lt;/head&gt;
&lt;body&gt;
    &lt;table border="1" width="400" height="150"&gt;
        &lt;tr&gt;
            &lt;td&gt;Row 1, Column 1&lt;/td&gt;
            &lt;td&gt;Row 1, Column 2&lt;/td&gt;
        &lt;/tr&gt;
        &lt;tr&gt;
            &lt;td&gt;Row 2, Column 1&lt;/td&gt;
            &lt;td&gt;Row 2, Column 2&lt;/td&gt;
        &lt;/tr&gt;
    &lt;/table&gt;
&lt;/body&gt;
&lt;/html&gt;</code></pre>
            </div>
        </div>
    </div>

    <script>
        function copyCode(button) {
            const container = button.parentElement;
            const code = container.querySelector('code').innerText;
            
            navigator.clipboard.writeText(code).then(() => {
                const originalText = button.innerText;
                button.innerText = 'Copied!';
                button.style.background = '#4ade80';
                
                setTimeout(() => {
                    button.innerText = originalText;
                    button.style.background = 'var(--accent-color)';
                }, 2000);
            }).catch(err => {
                alert('Failed to copy code: ', err);
            });
        }
    </script>
</body>
</html>
