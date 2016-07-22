
oninput可以实时的获取到输入的值，并作出响应，还是比较好用的

<input type=“text” oninput=“my()”>

<script>
function my(){
    var isNumeric = $.isNumeric($("#pass").val());
    if (isNumeric) {
        var temp = $("#pass").val().toString().split('.');
        if (temp.length ==2) {
            if(temp[1].length>=3){
                $("#pass").val(temp[0]+"."+temp[1].substring(0,2));
            }
        }
    }
};
</script>
