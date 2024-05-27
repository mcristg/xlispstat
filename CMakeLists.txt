CMAKE_MINIMUM_REQUIRED(VERSION 3.10)
# set the project name
PROJECT(xlisp)

set(CMAKE_C_STANDARD 99)

file(COPY_FILE ${CMAKE_CURRENT_SOURCE_DIR}/src/include/xlconfig.h.win ${CMAKE_CURRENT_SOURCE_DIR}/src/include/xlconfig.h)
file(COPY_FILE ${CMAKE_CURRENT_SOURCE_DIR}/src/include/sysvr4-foreign.h ${CMAKE_CURRENT_SOURCE_DIR}/src/include/foreign.h)

#add_compile_definitions(UNIX)
include_directories(${CMAKE_CURRENT_SOURCE_DIR}/src/include
                    ${CMAKE_CURRENT_SOURCE_DIR}/src/wintimes
					${CMAKE_CURRENT_SOURCE_DIR}/src/dirent
					${CMAKE_CURRENT_SOURCE_DIR}/src/dlfcn)
					
# add source files
set(XLISPOBJS
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xlarray.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xlbfun.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xlbignum.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xlcont.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xldbug.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xldmem.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xleval.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xlfio.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xlftab.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xlglob.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xlimage.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xlinit.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xlio.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xlisp.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xljump.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xllist.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xlpp.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xlprin.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xlrand.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xlread.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xlseq.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xlstr.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xlsubr.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xlsym.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xlsys.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xlstruct.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xlmath2.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xlmath3.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xltvec.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xlbcode.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xlbcutil.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xlshlib.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xlwrap.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xlmodule.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/dummycod.c
) # XLISPOBJS

set(OSOBJS
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xsdynload.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xssystem.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/unixprim.c
	${CMAKE_CURRENT_SOURCE_DIR}/src/dlfcn/dlfcn.c
) # OSOBJS

set(PLOTOBJS
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/unixstuff.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/dummygraph.c
) # PLOTOBJS

set(STATOBJS
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/basics.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/common.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/compound.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/dists.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/ddists.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/hrdwrobs.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/mats1.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/mats2.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/math.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/obinit.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/objects.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/optimize.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/sortdata.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/statinit.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/stats.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/utils.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/utils2.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/gamln.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/splines.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/kernel.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/lowess.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/cfft.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/betab.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/gammab.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/nor.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/ppnd.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/studentb.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/bivnor.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/linalg.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/cholesky.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/ludecomp.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/qrdecomp.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/svdecomp.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/makerot.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/eigen.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/minimize.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/blas.c
) # STATOBJS

set(GRAFOBJS
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xsiview2.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xsivint.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xsnewplt.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xsgraph.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xsiview3.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xsivwin.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xsiview.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xsivwin2.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/menus.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/dialogs.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/iviewdat.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/iviewscl.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/iview.c 
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/iviewint.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xshist.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xsnames.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xssctmat.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xsspin.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/xssctplt.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/windows.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/stmem.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/graphics.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/myplot.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/term.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/c/postscript.c
) # GRAFOBJS

# add the executable
ADD_EXECUTABLE(xlisp
               ${XLISPOBJS}
               ${OSOBJS}
			   ${PLOTOBJS}
			   ${STATOBJS}
			   ${GRAFOBJS}
)