## Release 0.6.2
 * Use high-watermark to prevent excessive buffering

## Release 0.6.1
 * Fixed queue overflow
 * Fixed OutOfMemoryError

## Release 0.6
 * Fixed problems caused by commands without response like putnr.

## Release 0.5
 * Improved stability and performance
 * Reduced code complexity by using [http://www.jboss.org/file-access/default/members/netty/freezone/api/3.1/org/jboss/netty/buffer/ChannelBuffer.html ChannelBuffer] of Netty
 * Experimental NettyNetworking

## Release 0.4
 * Fixed serious bug in NioNetworking
 * Removed RDB.Synchronized
 * Renamed TokyoTyrantClient to MRDB

## Release 0.3
 * Can specify value transcoder for commands directly
 * Debut of TokyoTyrantClient. It can access multiple server nodes which is replicated, but it has serious bug

## Release 0.2
Added various transcoders.
 * IntegerTranscoder for the addint
 * DoubleTranscoder for the adddouble
 * ByteTranscoder, LongTranscoder, FloatTranscoder and SerializableTranscoder for SerializingTranscoder.
 * SerializingTranscoder is the default value transcoder for TokyoTyrantClient

## Release 0.1.1
Aligned the RDB API to Tokyo Tyrant 1.1.9.
 * Renamed putrtt to putshl 

## Release 0.1
[http://www.bitbucket.org/EP/tokyotyrant-java/src/aa077f81f4ae/src/main/java/tokyotyrant/RDB.java RDB] is the only dependable interface. the RDB interface is similar to the official Tokyo Tyrant C/Perl/Ruby API.