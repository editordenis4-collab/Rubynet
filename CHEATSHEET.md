# Rubynet Syntax Cheatsheet

## Comments, Separators & End Data

```
# single-line comment
=begin
  multi-line block comment (column 0)
=end
a = 1; b = 2
x = 1 + \
    2
__END__
```

## Literals

```
# Numbers
42
1_000_000
0xFF
0X1a_2b
0b1010
0B11_00
0o755
0O644
0755
0d42
9007199254740993
3.14
1_000.25
1e5
1.2e-3
1.2E+3
1r
2i

# Strings & Characters
"hello #{expr}"
"hi #@ivar @@cvar #$gvar"
"nested #{"a#{1 + 2}"}"
'raw\nstring\'quote\\slash'
"foo" "bar"
"\a\b\e\f\n\r\s\t\v\0\77\x41\u0041\u{1F642}"
?a
?\n
?\t
?\r
?\b
?\e
?\a
?\v
?\f
?\s
?\0
?\77
?\x41
?\u0041
?\u{1F642}

# Percent Literals
%w(a b c)
%w[a b c]
%w{a b c}
%w<a b c>
%w|a b c|
%W(a #{x} c\nd)
%i(a b c)
%I(a #{x})
%q(raw #{not_interp})
%Q(interp #{x})
%(interp #{x})
%s(my_symbol)
%r(pat\d+)i
%x(echo hi)
%X(echo #{x})
`echo hi`

# Regex
/a(b|c)+/
/pat/i
/pat/m
/pat/x
/pat/imxounse

# Heredocs
<<EOF
hello #{name}
EOF
<<-EOF
  indented delimiter
  EOF
<<~EOF
  dedented line 1
    dedented line 2
EOF
<<'EOF'
literal #{not_interp}
EOF
<<"EOF"
interpolated #{x}
EOF
<<`EOF`
echo #{x}
EOF
pair = [<<A, <<B]
first
A
second
B

# Symbols
:sym
:sym?
:sym!
:sym=
:@ivar
:"interp #{x}"
:'raw sym'
:[]
:[]=
:+
:-
:*
:/
:%
:**
:==
:===
:!=
:=~
:!~
:<
:<=
:>
:>=
:<=>
:<<
:>>
:&
:|
:^
:~
:!

# Booleans, Nil, Arrays, Hashes, Ranges
true
false
nil
[]
[1, 2, 3]
[1, *arr, 4]
{}
{a: 1, "b" => 2, c:, "d": 4, "#{k}": 5, **other}
1..5
1...5
1..
1...
..5
...5
"a".."z"
"a"..."z"
```

## Variables, Constants & Pseudo-Variables

```
local = 1
@ivar = 2
@@cvar = 3
$gvar = 4
$1; $2; $3; $4; $5; $6; $7; $8; $9
$!; $?; $~; $&; $@; $/; $\; $$; $_; $:; $"; $'; $`; $+; $=; $;; $,; $.; $<; $>; $*; $%; $^
$stdin; $stdout; $stderr
STDIN; STDOUT; STDERR
CONST = 5
::CONST
self
__FILE__
__dir__
__LINE__
__method__
ARGV
RUBY_VERSION
RUBY_ENGINE
RUBY_ENGINE_VERSION
RUBY_PATCHLEVEL
RUBY_DESCRIPTION
RUBY_PLATFORM
```

## Assignment & Destructuring

```
x = 1
x += 1
x -= 1
x *= 2
x /= 2
x %= 3
x **= 2
x &= 1
x |= 2
x ^= 3
x <<= 1
x >>= 1
x ||= 10
x &&= 20
x ??= 30

a = b = c = 0
a, b = 1, 2
a, b = b, a
a, b = [1, 2]
a, b = *[1, 2]
a, *mid, b = [1, 2, 3, 4]
*head, last = [1, 2, 3]
first, * = [1, 2, 3]
a, (b, c) = [1, [2, 3]]
@a, obj.b, h[:c], $g = 1, 2, 3, 4

obj.prop = 1
obj.prop += 1
obj.prop ||= 1
obj.prop &&= 1
obj.prop ??= 1
arr[i] = 1
arr[i] += 1
arr[i] ||= 1
arr[i, j] = 1
h[:k] = 1
h[:k] += 1
h[:k] ||= 1
@x ||= 1
@x += 1
@x &&= 1
@x ??= 1

if (x = get_value)
  puts x
end
a && (b = 1)
a || (b = 2)
```

## Operators

```
# Arithmetic
a + b
a - b
a * b
a / b
a % b
a ** b
+a
-a

# Bitwise
a & b
a | b
a ^ b
~a
a << b
a >> b

# Comparison & Match
a == b
a != b
a === b
a <=> b
a =~ b
a !~ b
a < b
a <= b
a > b
a >= b

# Logical, Nil-Coalescing, Pipe & Safe Navigation
!a
not a
a && b
a || b
a and b
a or b
a ?? b
x |> f
f <| x
cond ? yes : no
obj&.method
obj&.method(arg) { |x| x }
expr rescue fallback
expr rescue fallback1 rescue fallback2

# Range
a..b
a...b
a..
a...
..b
...b
```

## I/O & Formatting

```
puts
puts "line"
puts "a", "b"
puts [1, 2]
print "inline"
print "a", "b"
p value
p a, b
pp value
pp a, b
warn "warning"
gets
readline
STDIN.gets
STDIN.readline
STDIN.read
STDOUT.write("x")
STDOUT.puts("x")
STDOUT.print("x")
STDERR.puts("e")
STDERR.print("e")
format("%s-%d", "v", 2)
sprintf("%04d %+d %-5s %.2f %e %E %g %x %X %o %b %B %c %p %%", 7, 3, "a", 1.5, 1.5, 1.5, 1.5, 255, 255, 8, 5, 5, 65, "hi")
printf("%s: %d\n", "count", 3)
"%s-%d" % ["v", 2]
"%*s" % [5, "hi"]
"%<name>s" % {name: "Rubynet"}
"%{name}" % {name: "Rubynet"}
```

## Conditionals

```
if c
  a
elsif d
  b
else
  e
end

if c then a elsif d then b else e end
if c: a else b end

unless c
  a
else
  b
end

unless c then a else b end

stmt if c
stmt unless c
stmt while c
stmt until c
stmt rescue fallback

r = if c then 1 else 2 end
r = unless c then 1 else 2 end

case val
when 1, 2 then "a"
when 3..9, *list then "b"
when /re/ then "regex"
when Integer then "int"
when ->(x) { x > 10 } then "big"
else "d"
end

case
when x > 0 then "pos"
when x < 0 then "neg"
else "zero"
end
```

## Pattern Matching

```
case val
in 1 | 2 | 3 => n then n
in 18.. if flag then "adult"
in ..0 unless skip then "non-pos"
in ^pin then "pinned"
in [a, b] then a + b
in [a, b, *rest] then rest
in [a, *, z] then [a, z]
in {name:} then name
in {name:, age: 18..} then name
in {name:, **rest} then rest
in {name:, **nil} then name
in Point[x, y] then [x, y]
in Point[x, *r] then r
in Mod::Point[x, y] then [x, y]
in Mod::Point then "type"
in x then x
in _ then "any"
else "no match"
end

val => [a, b]
val => {name:, **rest}
val => Point[x, y]
val => 1 | 2 => n
```

## Loops & Flow Control

```
while c
  body
end

while c do body end

until c
  body
end

until c do body end

begin
  body
end while c

begin
  body
end until c

for x in iter
  body
end

for x in iter do body end

for k, v in pairs
  body
end

loop do
  break
  break val
  next
  next val
end

break
break val
next
next val
redo
return
return val
return a, b
yield
yield a, b
block_given?
defined?(expr)
exit
exit 0
sleep 0.5
rand
rand(10)
rand(1..6)
srand
srand(42)
breakpoint
debugger
```

## Methods & Functions

```
def name
  1
end

def name(a, b = 1, *rest, k:, opt: 2, **kw, &blk)
  a + b
end

def name a, b
  a + b
end

def name(x) = x + 1
def self.cls_m(x) = x
def obj.sing_m(x) = x
def obj.sing_m(a, b = 1, &blk)
  a + b
rescue => e
  e.message
end

def forward(...) = target(...)
def anon_fwd(*, **, &) = target(*, **, &)
def destr((a, b)) = a

def +(o); end
def -(o); end
def *(o); end
def /(o); end
def %(o); end
def **(o); end
def ==(o); end
def ===(o); end
def !=(o); end
def =~(o); end
def !~(o); end
def <(o); end
def <=(o); end
def >(o); end
def >=(o); end
def <=>(o); end
def <<(o); end
def >>(o); end
def &(o); end
def |(o); end
def ^(o); end
def ~; end
def !; end
def -@; end
def +@; end
def [](k); end
def []=(k, v); end
def name=(v); end

undef m1, :m2
alias new_name old_name
alias :new_name :old_name
alias_method :new_name, :old_name
define_method(:m) { |x| x * 2 }
define_method(:m, proc_obj)

BEGIN { init }
END { cleanup }
at_exit { cleanup }
```

## Blocks, Procs, Lambdas & Composition

```
fn do
  body
end

fn do |x, y = 1, *r, k:, **kw, &blk|
  x + y
rescue => e
  e.message
else
  x
ensure
  cleanup
end

fn { |x| x * 2 }
fn { || 42 }
fn { |x; block_local| x }
fn { |(a, b)| a + b }
fn { _1 + _2 }
fn { it * 2 }
fn(&:upcase)
fn(&:+)
fn(&callback)
fn(&)

p = proc { |x| x }
p = Proc.new { |x| x }
l = lambda { |x| x }
l = -> { 1 }
l = ->(x) { x }
l = ->(x, y = 1, *r, k:, **kw, &b) { x + y }
l = -> x, y { x + y }
l = -> x do
  x
end
l = do |x|
  x * 2
end

p.call(1)
p[1]
p.(1)

(f << g).call(x)
(f >> g).call(x)
x |> f |> g
g <| (f <| x)

obj.tap { |o| }
obj.then { |o| }
obj.yield_self { |o| }
obj.itself
```

## Classes, Modules & Object Model

```
module M
  include Other
  prepend Trace
  extend Helpers
  module_function
  private_constant :X
end

module Outer::Inner
  CONST = 1
end

class Parent
end

class Child < Parent
  CONST = 1
  attr :d
  attr :e, true
  attr_reader :a, :b
  attr_writer :a, :b
  attr_accessor :c

  def initialize(x)
    @x = x
    super
    super()
    super(x)
    super(x) { }
  end

  def self.make = new

  protected
  def prot; end

  private
  def priv; end

  public
  def pub; end

  private :helper
  protected :internal
  public :api

  def initialize_copy(orig); end
  def method_missing(name, *args); end
  def respond_to_missing?(name, include_private = false); end
  def deconstruct; [@x]; end
  def deconstruct_keys(keys); {x: @x}; end
end

class Outer::Child < ::Parent
end

class << self
  def m; end
end

class << obj
  def m; end
end

obj.define_singleton_method(:m) { |x| x }
obj.define_singleton_method(:m, proc_obj)
obj.send(:m, 1)
obj.__send__(:m, 1)
obj.public_send(:m, 1)
send(:fn_name, 1)
__send__(:fn_name, 1)

obj.instance_variable_get(:@x)
obj.instance_variable_set(:@x, 1)
obj.instance_variable_defined?(:@x)
obj.instance_variables
obj.class
obj.type
obj.is_a?(C)
obj.kind_of?(C)
obj.instance_of?(C)
obj.respond_to?(:m)
obj.respond_to?(:m, true)
obj.respond_to?("m")
obj.nil?
obj.equal?(o)
obj.eql?(o)
obj.object_id
obj.__id__
obj.dup
obj.clone
obj.freeze
obj.frozen?
obj.inspect
obj.to_s
obj.display

C.ancestors
C.superclass
C.name
C.to_s
M.ancestors
M.name
M.to_s
M.const_get(:X)
M::Sub::ClassName
```

## Multiline Chaining

```
result = items
  .select { |x| x > 0 }
  .map { |x| x * 2 }
  &.sum

val = System
  ::Math
  ::Max(1, 2)
```

## Exceptions & Catch/Throw

```
begin
  raise
  raise "err"
  raise ArgumentError, "msg"
  raise MyError.new("msg")
  fail "err"
rescue Errno, ArgumentError => e
  e.message
  e.backtrace
  retry
rescue => e
  raise
else
  ok
ensure
  cleanup
end

def m
  body
rescue RuntimeError => e
  e.message
else
  ok
ensure
  cleanup
end

catch(:tag) do
  throw :tag
  throw :tag, value
end

# Built-in Types & Exceptions
Object; Module; Class; Enumerable; Comparable
Numeric; Integer; Float; String; Array; Hash; Symbol
TrueClass; FalseClass; NilClass; Regexp; Range; Proc; Method
Float::INFINITY; Float::NAN; Float::EPSILON; Float::MAX; Float::MIN
Integer.sqrt(16)
Exception; StandardError; RuntimeError; ArgumentError; FrozenError
TypeError; NameError; NoMethodError; ZeroDivisionError
IndexError; KeyError; RangeError; SystemStackError
NotImplementedError; IOError; StopIteration
```

## Core Built-In Methods

```
# Conversion
Integer("42"); Integer("ff", 16); Integer("0xff"); Integer("0b101"); Integer("0o77")
Float("3.14"); String(42); Array(x)

# Nil
nil.nil?; nil.to_s; nil.to_i; nil.to_f; nil.to_a; nil.empty?

# Numeric / Integer / Float
n.abs; n.floor; n.floor(2); n.floor(-1); n.ceil; n.ceil(2); n.round; n.round(2); n.round(-1)
n.to_i; n.to_f; n.to_r; n.to_c; n.to_s; n.to_s(2); n.to_s(16); n.to_s(36)
n.divmod(d); n.div(d); n.modulo(d); n.remainder(d); n.fdiv(d)
n.pow(e); n.pow(e, m); n.gcd(o); n.lcm(o)
n.clamp(lo, hi); n.clamp(lo..hi); n.between?(lo, hi)
n.succ; n.next; n.pred; n.truncate
n.even?; n.odd?; n.zero?; n.positive?; n.negative?
n.integer?; n.nan?; n.finite?; n.infinite?
n.chr; n.ord; n.digits; n.digits(2); n.digits(16)
n.times { |i| }; n.upto(m) { |i| }; n.downto(m) { |i| }
n.step(to); n.step(to, by); n.step(to, by) { |i| }

# String
s[i]; s[i, len]; s[a..b]; s[/re/]; s["sub"]
s + t; s * 3; s << t; s % args; s =~ /re/; s !~ /re/
s.length; s.size; s.bytesize; s.empty?
s.upcase; s.upcase!; s.downcase; s.downcase!; s.capitalize; s.capitalize!; s.swapcase
s.strip; s.strip!; s.trim; s.lstrip; s.lstrip!; s.rstrip; s.rstrip!
s.chomp; s.chomp!; s.chomp(sfx); s.chop
s.reverse; s.reverse!; s.chars; s.each_char { |c| }
s.bytes; s.each_byte { |b| }; s.unpack("C*")
s.grapheme_clusters; s.each_grapheme_cluster { |g| }
s.lines; s.each_line { |l| }
s.split; s.split(sep); s.split(sep, lim); s.split(/re/); s.split(/re/, lim)
s.include?(x); s.contains?(x); s.start_with?(a, b); s.start_with?(/re/); s.end_with?(a, b)
s.index(x); s.index(/re/); s.rindex(x)
s.slice(i); s.slice(i, len); s.slice(a..b); s.substring(i, len)
s.gsub(a, b); s.gsub!(a, b); s.gsub(/re/, rep); s.gsub(/re/, hash); s.gsub(/re/) { |m| }; s.gsub("pat") { |m| }
s.sub(a, b); s.sub!(a, b); s.sub(/re/, rep); s.sub(/re/, hash); s.sub(/re/) { |m| }; s.replace(x)
s.match(re); s.match(str); s.match?(re); s.match?(str)
s.scan(re); s.scan(re) { |m| }; s.scan(str)
s.tr(a, b); s.delete(set); s.count(set); s.squeeze; s.squeeze(set)
s.prepend(a, b); s.insert(i, t); s.concat(a, b); s.delete_prefix(p); s.delete_suffix(p)
s.partition(sep); s.rpartition(sep)
s.center(w); s.center(w, pad); s.ljust(w); s.ljust(w, pad); s.rjust(w); s.rjust(w, pad)
s.hex; s.oct; s.ord; s.chr; s.succ; s.next
s.casecmp(o); s.casecmp?(o); s.eql?(o); s.between?(a, b)
s.to_i; s.to_i(base); s.to_f; s.to_sym; s.intern; s.to_str; s.to_json
s.format(*args); s.ascii_only?; s.encoding; s.valid_encoding?
s.encode; s.force_encoding; s.unicode_normalize; s.scrub; s.b; s.hash

# Symbol
:a.to_sym; :a.intern; :a.name; :a.id2name; :a.to_s; :a.hash
:a.start_with?(p); :a.end_with?(p); :a.upcase; :a.downcase; :a.length; :a.size

# Regexp & MatchData
/pat/i.match(s); /pat/.match?(s); /pat/ =~ s; /pat/.source
Regexp.escape(s)
md = s.match(/(?<k>\w+)/); md[0]; md[1]; md[:k]; md["k"]

# Array
Array.new; Array.new(3); Array.new(3, 0); Array.new(3) { |i| i * 2 }; Array.new(iter)
Array[1, 2, 3]
a[i]; a[i, len]; a[r]; a[i] = v
a + b; a - b; a * 3; a * ","; a & b; a | b; a << x
a.length; a.size; a.count; a.count(x); a.count { |x| }; a.empty?
a.first; a.first(n); a.last; a.last(n); a.at(i)
a.fetch(i); a.fetch(i, d); a.fetch(i) { |idx| }
a.push(x, y); a.append(x, y); a.pop; a.shift; a.unshift(x, y); a.prepend(x, y)
a.clear; a.delete(x); a.delete(x) { fallback }; a.delete_at(i); a.delete_if { |x| }; a.replace(other)
a.concat(b, c); a.insert(i, x, y)
a.fill(v); a.fill(v, start); a.fill(v, start, len); a.fill(v, i...j); a.fill { |i| }; a.fill(start, len) { |i| }
a.include?(x); a.contains?(x); a.index(x); a.index { |x| }; a.rindex(x); a.rindex { |x| }; a.join; a.join(sep)
a.reverse; a.reverse!; a.sort; a.sort { |x, y| x <=> y }; a.sort!; a.sort_by { |x| }; a.sort_by! { |x| }
a.uniq; a.uniq { |x| }; a.uniq!; a.uniq! { |x| }; a.compact; a.compact!; a.flatten; a.flatten(depth)
a.take(n); a.drop(n); a.take_while { |x| }; a.drop_while { |x| }
a.sum; a.sum(init); a.sum { |x| }; a.min; a.min(n); a.max; a.max(n); a.minmax
a.min_by { |x| }; a.max_by { |x| }; a.minmax_by { |x| }
a.each { |x| }; a.each_with_index { |x, i| }; a.each_index { |i| }; a.reverse_each { |x| }
a.each_slice(n); a.each_slice(n) { |s| }; a.each_cons(n); a.each_cons(n) { |c| }; a.each_with_object(o) { |x, o| }
a.map { |x| }; a.map! { |x| }; a.collect { |x| }; a.collect! { |x| }
a.flat_map { |x| }; a.collect_concat { |x| }; a.filter_map { |x| }
a.select { |x| }; a.select! { |x| }; a.filter { |x| }; a.filter! { |x| }; a.find_all { |x| }
a.reject { |x| }; a.reject! { |x| }; a.keep_if { |x| }
a.find { |x| }; a.detect { |x| }; a.find_index(x); a.find_index { |x| }
a.reduce { |acc, x| }; a.reduce(init) { |acc, x| }; a.reduce(:+); a.inject(0, :+)
a.any?; a.any? { |x| }; a.all?; a.all? { |x| }; a.none?; a.none? { |x| }; a.one?; a.one? { |x| }
a.group_by { |x| }; a.partition { |x| }; a.tally
a.zip(b, c); a.zip(b) { |row| }; a.product(b, c); a.product(b) { |x, y| }
a.combination(k); a.combination(k) { |c| }; a.permutation(k); a.permutation(k) { |p| }
a.transpose; a.rotate; a.rotate(n); a.sample; a.sample(n); a.shuffle; a.shuffle!
a.cycle { |x| }; a.cycle(n); a.cycle(n) { |x| }
a.slice(i); a.slice(i, n); a.slice(r); a.values_at(i, j); a.dig(i, j)
a.assoc(k); a.rassoc(v); a.bsearch { |x| }; a.bsearch_index { |x| }
a.difference(b); a.intersection(b); a.union(b); a.intersect?(b)
a.grep(pat); a.grep(pat) { |x| }; a.grep_v(pat); a.grep_v(pat) { |x| }
a.chunk { |x| }; a.slice_before(pat); a.slice_before { |x| }; a.slice_when { |x, y| }; a.chunk_while { |x, y| }
a.map.with_index { |x, i| }; a.map.with_index(1) { |x, i| }; a.each.with_object(o) { |x, o| }
a.next; a.peek; a.rewind
a.to_h; a.to_h { |x| [k, v] }; a.to_a; a.to_ary; a.entries; a.lazy; a.to_json

# Hash
Hash.new; Hash.new(default); Hash.new { |h, k| h[k] = [] }
Hash[:a, 1, :b, 2]; Hash[[[:a, 1], [:b, 2]]]
h[k]; h[k] = v
h.length; h.size; h.count; h.count { |k, v| }; h.empty?
h.keys; h.values; h.has_key?(k); h.key?(k); h.include?(k); h.member?(k); h.has_value?(v); h.value?(v)
h.delete(k); h.delete_if { |k, v| }; h.clear; h.store(k, v)
h.fetch(k); h.fetch(k, d); h.fetch(k) { |k| }; h.fetch_values(k1, k2); h.fetch_values(k1, k2) { |k| }
h.merge(o); h.merge(o) { |k, v1, v2| }; h.merge!(o); h.merge!(o) { |k, v1, v2| }; h.update(o)
h.compact; h.compact!; h.invert; h.key(v); h.slice(k1, k2); h.except(k1, k2); h.values_at(k1, k2); h.dig(k1, k2)
h.default; h.default(k); h.default = v; h.default_proc
h.compare_by_identity; h.compare_by_identity?
h.transform_keys { |k| }; h.transform_keys(map); h.transform_keys! { |k| }
h.transform_values { |v| }; h.transform_values! { |v| }
h.each { |k, v| }; h.each_pair { |pair| }; h.each_key { |k| }; h.each_value { |v| }
h.each_with_index { |k, v, i| }; h.each_with_object(o) { |pair, o| }
h.map { |k, v| }; h.select { |k, v| }; h.select! { |k, v| }; h.filter { |k, v| }; h.filter! { |k, v| }
h.reject { |k, v| }; h.reject! { |k, v| }; h.keep_if { |k, v| }; h.find { |k, v| }; h.detect { |k, v| }
h.find_all { |k, v| }; h.group_by { |pair| }; h.partition { |pair| }; h.flat_map { |pair| }; h.filter_map { |pair| }
h.min; h.min(n); h.min { |a, b| }; h.max; h.max(n); h.max { |a, b| }; h.minmax; h.minmax { |a, b| }
h.min_by { |pair| }; h.max_by { |pair| }; h.minmax_by { |pair| }
h.sum; h.sum(init); h.sum { |pair| }; h.sort; h.sort { |a, b| }; h.sort_by { |k, v| }
h.reduce(0) { |acc, pair| }; h.inject(0) { |acc, pair| }
h.any?; h.all?; h.none?; h.one?; h.grep(pat); h.grep_v(pat); h.first; h.first(n)
h.entries; h.to_h; h.to_h { |pair| [k, v] }; h.to_a; h.to_json

# Range & Lazy
Range.new(1, 5); Range.new(1, 5, true)
r.to_a; r.include?(x); r.cover?(x); r.first; r.first(n); r.begin; r.last; r.last(n); r.end; r.size; r.count
r.each { |x| }; r.each_with_index { |x, i| }; r.map { |x| }; r.collect { |x| }
r.select { |x| }; r.filter { |x| }; r.reject { |x| }; r.find { |x| }; r.detect { |x| }
r.reduce(0) { |a, x| }; r.inject(0) { |a, x| }; r.any?; r.all?; r.none?; r.sum; r.min; r.max; r.sort_by { |x| }
r.step(by); r.step(by) { |x| }
(1..).first(5)
(1..).lazy.map { _1 * 2 }.select { _1.even? }.reject { _1 < 4 }.flat_map { [_1] }.with_index.take_while { true }.drop_while { false }.take(3).drop(0).first(2)
lz.to_a; lz.force; lz.eager; lz.entries; lz.each { |x| }; lz.inspect; lz.to_s
```

## Auto-Prelude Stdlib

```
# Struct & Data
Point = Struct.new(:x, :y)
PointKw = Struct.new(:x, :y, keyword_init: true)
pt = Point.new(10, 20)
pt.x; pt.y; pt.x = 30; pt[0]; pt[:y]; pt[0] = 1; pt[:y] = 2
pt.members; pt.to_a; pt.deconstruct; pt.to_h; pt.deconstruct_keys(nil); pt.each { |v| }; pt == other; pt.to_s; pt.inspect
Rec = Data.define(:x, :y)
rec = Rec.new(x: 1, y: 2)

# Set
s = Set.new([1, 2, 2])
s = Set[1, 2, 3]
s.add(3); s.add?(3); s << 4; s.delete(1); s.delete?(1); s.clear; s.merge(o)
s.include?(2); s.member?(2); s.size; s.length; s.count; s.empty?; s.to_a; s.to_set
s.each { |x| }; s.map { |x| }; s.select { |x| }; s.reject { |x| }; s.sort
s.union(o); s.intersection(o); s.difference(o); s | o; s & o; s - o; s.subset?(o); s.superset?(o); s == o; s.to_s; s.inspect

# Enumerator
e = Enumerator.new do |y|
  y << 1
  y.yield(2)
end
e.take(2)
e.each { |x| }

# WeakRef & Singleton
wr = WeakRef.new(obj); wr.weakref_alive?; wr.__getobj__
class App
  include Singleton
end
App.instance

# Time & Date
t = Time.now; t = Time.utc; t = Time.new(2027, 1, 1, 12, 0, 0); t = Time.parse("2027-01-01T00:00:00Z")
t.year; t.month; t.day; t.hour; t.min; t.sec; t.wday; t.utc; t.getlocal; t.getlocal("+07:00")
t.to_i; t.to_f; t + 60; t - 60; t2 - t; t == t2; t <=> t2; t.to_s
t.strftime("%Y-%m-%d %B %b %H:%M:%S")

d = Date.today; d = Date.new(2027, 1, 1); d = Date.parse("2027-01-01")
d.year; d.month; d.day; d.wday; d + 1; d - 1; d2 - d; d.next_day; d.prev_day; d.next_month; d.prev_month; d.leap?; d == d2; d <=> d2; d.to_s

# Math
Math::PI; Math::E
Math.sqrt(x); Math.sin(x); Math.cos(x); Math.tan(x); Math.log(x); Math.log10(x); Math.exp(x); Math.abs(x)

# File, Dir & FileUtils
File.exist?(p); File.exists?(p); File.file?(p); File.directory?(p); File.size(p); File.mtime(p)
File.basename(p); File.basename(p, ".rbn"); File.extname(p); File.dirname(p); File.join("a", "b"); File.expand_path(p)
File.read(p); File.write(p, txt); File.readlines(p); File.readlines(p, chomp: true)
File.foreach(p) { |l| }; File.rename(a, b); File.copy(a, b); File.delete(p)
File.open(p, "w") { |f| f.puts("x"); f.write("y"); f << "z" }
File.open(p, "a") { |f| f.puts("more") }
File.open(p, "r") { |f| f.read; f.gets; f.readlines; f.each_line { |l| } }
f = File.open(p, "r"); f.close
Dir.exist?(p); Dir.mkdir(p); Dir.pwd; Dir.children(p)
FileUtils.mkdir_p(p); FileUtils.cp(a, b); FileUtils.mv(a, b); FileUtils.rm(p); FileUtils.rm_rf(p)

# JSON, CSV & Base64
JSON.generate(obj); JSON.pretty_generate(obj); JSON.parse(str); JSON.parse(str, symbolize_names: true)
CSV.parse(str); CSV.parse(str, headers: true); CSV.generate_line(row); CSV.split_line(line)
CSV.read(p); CSV.foreach(p, headers: true) { |r| }; CSV.open(p, "w") { |w| w << [1, 2] }
Base64.strict_encode64(str); Base64.strict_decode64(str)

# Thread, Mutex & Queue
th = Thread.new(arg) { |a| a * 2 }; th.join; th.value; th.alive?
mx = Mutex.new; mx.lock; mx.unlock; mx.synchronize { }
q = Queue.new; q.push(x); q << x; q.pop; q.shift; q.size; q.length; q.empty?

# ENV, Net::HTTP, Digest, SecureRandom, Benchmark, Logger, BigDecimal, Rational, ObjectSpace, system
ENV["KEY"]; ENV["KEY"] = "val"; ENV.key?("KEY"); ENV.fetch("KEY", "def"); ENV.fetch("KEY") { |k| }
u = URI("https://example.com"); Net::HTTP.get(u); res = Net::HTTP.get_response(u); res.code; res.body
Digest::SHA256.hexdigest(t); Digest::SHA1.hexdigest(t); Digest::MD5.hexdigest(t)
SecureRandom.random_bytes(16); SecureRandom.hex(16); SecureRandom.base64(16); SecureRandom.uuid; SecureRandom.random_number(100)
Benchmark.realtime { }; Benchmark.measure("lbl") { }; Benchmark.bm { |x| x.report("a") { } }; Benchmark.bmbm { |x| }
log = Logger.new(STDOUT); log.level = Logger::INFO; log.progname = "app"; log.formatter = ->(lvl, time, prog, msg) { "#{lvl}: #{msg}\n" }
log.debug(m); log.info(m); log.warn(m); log.error(m); log.fatal(m); log.add(1, "INFO", m); log.close
a = BigDecimal("1.23"); b = BigDecimal("4.56"); a + b; a - b; a * b; a / b; a == b; a.to_f; a.to_s; a.inspect; a.value
r = Rational(1, 2); r2 = Rational(1, 3); r + r2; r - r2; r * r2; r / r2; r == r2; r.numerator; r.denominator; r.to_f; r.to_s; r.inspect
ObjectSpace.memsize_of(obj)
system("echo ok")
```

## .NET / CLR Interop

```
# Loading & Importing
require "System.Text.Json"
require "Avalonia.Desktop"
require_relative "./helper"
require_dll "./lib.dll"
reference "./lib.dll"
nuget "Newtonsoft.Json", "13.0.3"
using System.Text.Json
using "System.IO"
using ListAlias = System.Collections.Generic.List

# Built-in CLR Type Aliases
Int; Long; Short; Float; Double; Bool; Decimal; Byte
int; long; short; float; double; bool; decimal; byte; sbyte; uint; ulong; ushort; char; string; object

# Types, Generics, Arrays & Construction
sb = System::Text::StringBuilder.new
sb = System.Text.StringBuilder.new
dt = System::DateTime.new(2027, 1, 1)
opt = MyOptions.new(Title: "Hi", Width: 800)
obj = new(System::Text::StringBuilder)
list = System::Collections::Generic::List[String].new
dict = System::Collections::Generic::Dictionary[String, Int].new
arr = System::String[].new
arr = System::String[].new(0)
arr = System::String[].new("a", "b")
arr = System::String[].new(["a", "b"])
val = obj.GenericMethod[Int](arg)
val = obj.GenericMethod[Int](arg) { |x| x }
t = clr("System.Collections.Generic.List", Int)
typeof(obj)

# Named Arguments, out/ref, Disposable & Proxy
obj.Method(arg1, paramName: value)
o = clr_out
r = clr_ref(10)
obj.TryMethod("123", o)
o.Value
ret, out_val = obj.TryMethod("123")
clr_using(resource) { |res| }
proxy = clr_proxy(IMyInterface, { Method: ->(x) { x } })
proxy = clr_proxy(IMyInterface, handler_obj)

# Events
handler = ->(sender, e) { puts e }
obj.SomeEvent += handler
obj.SomeEvent += do |sender, e|
end
obj.SomeEvent -= handler

# Subclassing, Interfaces & DI
class MySub < SomeClrClass
  include ISomeInterface
end
services.AddSingleton(IMyService, MyImpl)
services.AddScoped(IMyService, MyImpl)
services.AddTransient(IMyService, MyImpl)
provider.GetService(MyImpl)
provider.GetRequiredService(MyImpl)

# Async / Await & IAsyncEnumerable
async def fetch(client, url)
  await client.GetStringAsync(url)
end
await task
async_stream.each { |x| }
async_stream.to_a
async_stream.map { |x| }
async_stream.select { |x| }
async_stream.first

# GC
GC.start
GC.stat
GC.count
GC.disable
GC.enable
```

## CLI Commands & Package Management

```bash
# Run, check & build
rubynet main.rbn
rubynet check main.rbn
rubynet build main.rbn [--windows-x64|--linux-x64|--macos-x64|--dll|--rbc] [-o output]

# Package management (with dependency resolution, size preview & y/N confirmation)
rubynet install <PackageId> [version] [--prerelease]
rubynet uninstall <PackageId> [...]
rubynet remove <PackageId> [...]
rubynet list
rubynet packages

# Two-way conversion
rubynet cs main.rbn [-o output]    # .rbn -> .cs + auto-generated .csproj
rubynet rbn main.cs [-o output]    # .cs  -> .rbn (experimental)

# Disable ANSI colors in CLI output
NO_COLOR=1 rubynet list
```

## Universal .NET Interop Notes (Current Runtime)

- **Auto-chaining `require`:** `require "Lib"` automatically loads installed companion packages sharing the same dot-prefix (e.g. `Lib.*`) and parent packages when requiring `Lib.Sub`.
- **`ref` / `out` overrides:** `class MySub < BaseClass` supports overriding abstract/virtual CLR methods with `ref` and `out` parameters.
- **Custom Attributes (runtime helper):** `ClrSubclassBuilder.AddClassAttribute(cls, typeof(MyAttribute), args)` attaches CLR attributes when emitting subclasses.
- **`Expression<Func<...>>`:** closures with AST support translate to `.NET Expression Trees` (properties, fields, arithmetic, comparisons, logical ops, method calls, ternaries, conversions, nullables), falling back to `Expression.Invoke` when unsupported.
- **.NET 10 / .NET 11:** `.NET 10` is the baseline; `net11.0` targets and DLLs are only selected when running on a `.NET 11+` runtime (`Environment.Version.Major >= 11`).
- **Error classification:** undefined names ending in `?`/`!` (e.g. `include?`) and lowercase names are classified as Rubynet methods/variables rather than `.NET` types.
