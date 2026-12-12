FROM almalinux:9
ARG course="docker" \
    trainer="sivakumar" \
    duration="10HR"
ENV course=${course} \
    trainer=${trainer} \
    duration=${duration}
RUN echo "course name: ${course}, trainer name: ${trainer}, duration:${duration}"
CMD ["sleep", "300"]

# ARG version
# FROM almalinux:${version:-9}
# ARG course="docker" \
#     trainer="sivakumar" \
#     duration="12HR"
# ENV course=${course} \
#     trainer=${trainer} \
#     duration=${duration}
#     RUN echo "course name: ${course}, trainer name: ${trainer} duration:${duration} version:${version}"
#     CMD ["sleep", "300"]