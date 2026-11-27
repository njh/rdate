AC_PREREQ([2.69])

AC_INIT([rdate], [1.5],
        [https://github.com/njh/rdate/issues], [rdate],
        [https://github.com/njh/rdate])
AC_CONFIG_SRCDIR([src/rdate.c])
AC_CONFIG_AUX_DIR([build-aux])
AC_CONFIG_HEADERS([src/config.h])
AM_INIT_AUTOMAKE([1.13 -Wall])



dnl ############# Configure Arguments

AC_ARG_ENABLE([debug],
  [AS_HELP_STRING([--enable-debug],
                  [build with debugging symbols and -Werror @<:@default=no@:>@])],
  [], [enable_debug=no])



dnl ############# Compiler and tools Checks

AC_PROG_CC
AC_USE_SYSTEM_EXTENSIONS



dnl ############## Library and Function Checks

AC_SEARCH_LIBS([socket], [socket])
AC_SEARCH_LIBS([getaddrinfo], [nsl socket], [],
  [AC_MSG_ERROR([getaddrinfo() is required to build rdate])])
AC_SEARCH_LIBS([logwtmp], [util], [],
  [AC_MSG_ERROR([logwtmp() is required to build rdate])])

AC_CHECK_FUNCS([sigaction])



dnl ############## Header Checks

AC_CHECK_HEADERS([time.h sys/time.h libutil.h util.h utmp.h unistd.h])



dnl ############## Type checks

AC_TYPE_UINT32_T



dnl ############## Compiler and Linker Flags

WARN_CFLAGS=""
AS_IF([test "x$GCC" = xyes], [WARN_CFLAGS="-Wall"])

AS_IF([test "x$enable_debug" = xyes], [
  AC_DEFINE([DEBUG], [1], [Define to 1 if debugging is enabled.])
  WARN_CFLAGS="$WARN_CFLAGS -g -Werror"
])

AC_SUBST([WARN_CFLAGS])



dnl ############## Final Output

AC_CONFIG_FILES([Makefile src/Makefile])
AC_OUTPUT

AC_MSG_NOTICE([
  $PACKAGE_NAME $PACKAGE_VERSION

  Compiler:   $CC
  CFLAGS:     $CFLAGS $WARN_CFLAGS
  Libraries:  $LIBS
  Debugging:  $enable_debug

Now type 'make' and then 'make install'.])
