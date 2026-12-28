---
description: >-
  Cortex Query Language supports specific comparison, boolean, and set operators
  in Cortex Cloud.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Supported operators

Cortex Query Language (XQL) queries support the following comparison, boolean, string, range, and add operators.

See [filter](https://app.gitbook.com/s/fUtoMSNyY2P8jbK3cQsM/readme/stages/filter), [join](https://app.gitbook.com/s/fUtoMSNyY2P8jbK3cQsM/readme/stages/join), [incidr](https://app.gitbook.com/s/fUtoMSNyY2P8jbK3cQsM/readme/functions/incidr), and [incidr6](https://app.gitbook.com/s/fUtoMSNyY2P8jbK3cQsM/readme/functions/incidr6) for related XQL reference material.

<table data-header-hidden><thead><tr><th></th><th></th></tr></thead><tbody><tr><td>Operator</td><td>Description</td></tr><tr><td>Comparison operators</td><td></td></tr><tr><td>=, !=</td><td>Equal, Not equal</td></tr><tr><td>&#x3C;, &#x3C;=</td><td>Less than, Less than or equal to</td></tr><tr><td>>, >=</td><td>Greater than, Greater than or equal to</td></tr><tr><td>Boolean operators</td><td></td></tr><tr><td>and</td><td>Boolean and</td></tr><tr><td>or</td><td>Boolean or</td></tr><tr><td>not</td><td>Boolean not</td></tr><tr><td>intersects</td><td>Returns true if any of the values you want to look for are included in the results of the query.</td></tr><tr><td>does not intersect</td><td>Returns true if all of the values you want to look for are not present in the results of the query.</td></tr><tr><td>cidr_contains_cidr</td><td><p>Checks whether one CIDR range is fully contained within another CIDR range. Returns true when every IP address in the inner CIDR range is contained within the outer CIDR range. It returns false otherwise. Both arguments are strings in CIDR notation, such as <em>10.0.0.0/8</em>.</p><p>Syntax: <code>cidr_contains_cidr(&#x3C;outer_cidr>, &#x3C;inner_cidr>)</code></p><p>Example: <code>cidr_contains_cidr("192.168.0.0/16", "192.168.1.0/24")</code> returns true because 192.168.1.0/24 lies entirely within 192.168.0.0/16.</p></td></tr><tr><td>String and range operators</td><td></td></tr><tr><td>IN, NOT IN</td><td><p>Returns true if the integer or string field value is one of the options specified. For example:</p><p><code>action_local_port in(5900,5999)</code></p><p>For string field values, wildcards are supported. In this example a wildcard (<code>*</code>) is used to search if the value contains the strings <code>"word_1"</code> or <code>"word_2"</code> anywhere in the output, or exactly matches the string <code>"word"</code>:</p><p><code>str_field in ("*word_1*", "*word_2*", "word")</code></p></td></tr><tr><td>CONTAINS, NOT CONTAINS</td><td><p>Performs a search for an integer or string. Returns true if the specified string is contained in the field. <code>Contains</code> and <code>Not Contains</code> are also supported within arrays for integers and strings.</p><p><strong>Example:</strong></p><pre><code>lowercase(actor_process_image_name) contains "psexec"
</code></pre></td></tr><tr><td>~=</td><td><p>Matches a regular expression.</p><p><strong>Example:</strong></p><pre><code>action_process_image_name ~= ".*?[.](?:pdf|docx)[.]exe"
</code></pre></td></tr><tr><td>INCIDR, NOT INCIDR</td><td><p>Performs a search for an IPv4 address or IPv4 range using CIDR notation, and returns true if the address is in range.</p><p><strong>Example:</strong></p><pre><code>action_remote_ip incidr "192.1.1.1/24"
</code></pre><p>Multiple CIDRs use comma-separated syntax. The logical <code>OR</code> applies between ranges.</p><p><strong>Example:</strong></p><pre><code>action_remote_ip incidr "192.168.0.0/24, 1.168.0.0/24"
</code></pre><p>IPv4 addresses and ranges can be quoted strings or string fields.</p></td></tr><tr><td>INCIDR6, NOT INCIDR6</td><td><p>Performs a search for an IPv6 address or IPv6 range using CIDR notation, and returns true if the address is in range.</p><p><strong>Example:</strong></p><pre><code>action_remote_ip incidr6 "3031:3233:3435:3637:0000:0000:0000:0000/64"
</code></pre><p>Multiple CIDRs use comma-separated syntax. The logical <code>OR</code> applies between ranges.</p><p><strong>Example:</strong></p><pre><code>action_remote_ip incidr6 "2001:0db8:85a3:0000:0000:8a2e:0000:0000/64, fe80::/10"
</code></pre><p>IPv6 addresses and ranges can be quoted strings or string fields.</p></td></tr><tr><td>Add operator for tagging</td><td></td></tr><tr><td>add</td><td><p>The <code>add</code> operator adds one or more tags to a field.</p><p><strong>Example:</strong></p><ul><li><p><strong>Adding a single tag</strong></p><pre><code>dataset = xdr_data
| tag add "test"
</code></pre></li><li><p><strong>Adding a list of tags</strong></p><pre><code>dataset = xdr_data
| tag add "test1", "test2", "test3"
</code></pre></li></ul></td></tr></tbody></table>
