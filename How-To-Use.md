Instructions on using this crate in your projects. This assumes you have an [EGT](http://goldparser.org/doc/egt/index.htm) created by running your grammar through the [builder](http://goldparser.org/builder/index.htm). Instructions on doing that can be found [here](http://goldparser.org/doc/builder-cmd/index.htm).

Install the `goldparser-rs` crate to get the `egtutil` binary.

```
cargo install goldparser-rs
```

Alternatively, you can grab it on github and make it yourself.

```
git clone https://github.com/droidengineer/goldparser-rs.git
cd goldparser-rs
cargo build
```

Generate your Rust LLAR parser from your grammar table:
```
>goldprog <EGT> <Rust Template> [Target File]
goldprog lang.egt ./template/rust parser.rs
```
This will generate a skeleton parser called parser.rs. It is in this generated parser that you will place your custom code for the rules in your language. This rust file goes in your project.


Edit _Cargo.toml_:
```
[dependencies]
...
goldparser-rs = "0.1"
```

In your code:



# Working with the source
Grab this repository:
```
git clone https://github.com/droidengineer/goldparser-rs.git
```


