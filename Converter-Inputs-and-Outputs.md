## Input formats
<dl>
<dt>DTBook</dt>
<dd>DTBook is the primary input format.</dd>
<dt>Epub 3</dt>
<dd>Epub 3 is supported.</dd>
<dt>HTML</dt>
<dd>HTML is supported, but it must be well-formed XML, meaning that not all HTML will be accepted, even if it is technically valid HTML.</dd>
<dt>OBFL</dt>
<dd>OBFL is the format used in Dotify to express the formatting. All other formats will be translated to OBFL before formatting.</dd>
<dt>XML</dt>
<dd>Rudimentary support for any well-formed XML is implemented using a heuristic paragraph detection: elements that contain text (but don’t have ancestors that do) are considered paragraphs. All other elements are ignored, but text content is always preserved.</dd>
<dt>Plain text</dt>
<dd>Plain text is supported by looking for new line characters (CR/LF). The output is designed to mimic the layout of the input, but with hyphenation, translation and pagination applied to it.</dd>
</dl>

## Output formats
<dl>
<dt>PEF</dt>
<dd>PEF is the primary output format.</dd>
<dt>Ascii Braille</dt>
<dd>Ascii braille is supported for a variety of locales.</dd>
<dt>Plain text</dt>
<dd>Plain text is supported. Either bypassing translation or outputting Unicode braille. If translation is bypassed, row lengths are measured in characters (which may require more braille cells when viewed with a braille display).</dd>
<dt>OBFL</dt>
<dd>OBFL output is supported for later use, or debugging.</dd>
</dl>