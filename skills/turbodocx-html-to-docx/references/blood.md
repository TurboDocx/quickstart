# html-to-docx for Blood

The [Blood](https://github.com/anomalyco/blood) port of `@turbodocx/html-to-docx`. It writes the same documents as
version 1.25.0 of the JavaScript library. Repository: https://github.com/TurboDocx/html-to-docx-blood

## Install

It needs Blood 0.0.30 exactly: `toolchain: "0.0.30"` in `package.blood`. The port has the version of the JavaScript
library it equals; use the newest [release](https://github.com/TurboDocx/html-to-docx-blood/releases):

```bash
blood pkg add github:TurboDocx/html-to-docx-blood@v1.25.0 --name html_to_docx
```

## Convert

The package does no I/O. The program passes it a `Host`, which downloads pictures, draws SVGs and translates
equations, or says that it cannot. This one handles text, tables, lists and embedded (`data:`) pictures:

```
namespace demo

layer Offline(): html_to_docx.Host {
    fn now_ms() -> i64 { 1798761600000 }
    fn media_id(n: u64) -> str { "$n" }
    fn download(request: html_to_docx.Request, attempt: u64) -> html_to_docx.Download fails { html_to_docx.Error } {
        fail .Failed { message: "Network error: offline" }
    }
    fn rasterize(svg: [u8], width: Option<u64>, height: Option<u64>, density: u64) -> Vec<u8> fails { html_to_docx.Error } {
        fail .Failed { message: "Sharp is not installed" }
    }
    fn math(mathml: str, display: bool) -> std.json.Value fails { html_to_docx.Error } {
        fail .Failed { message: "no equations" }
    }
}

pub fn main() fails { std.sys.IoError, html_to_docx.Error } {
    provide { std.sys.Host, Offline() } {
        let made = html_to_docx.convert(html_to_docx.Input { html: .Str { value: "<h1>Hello</h1><p>From <b>Blood</b>.</p>" } })?
        std.sys.Fs.write("hello.docx", made.docx)?
    }
}
```

Give `package.blood` the capabilities `caps: [.Fs, .Stdio, .Clock]`, then run `blood run demo.main`.

`convert` returns the document as bytes in `made.docx`. `Input` also takes `header`, `footer` and `options`, as JSON.
The options are those of the JavaScript library: see "Document Options" in `usage.md`.

## Gotchas

- Use the real time in `now_ms` and a random id in `media_id`. The fixed values above only suit a demo.
- **HTML from other people:** a `download` that fetches pictures must refuse private addresses. Check the address it
  connects to, on every redirect too. `Host` and `Request` in the package's `src/html_to_docx.blood` say what else is
  expected. Keep refusing downloads, as above, unless the user needs linked pictures.
- A failed conversion is `html_to_docx.Error`. Handle it where the program can report it.
- Blood is young and changes between versions. Run `blood guide` before you write any, and `blood check --all-errors`
  after every edit.
